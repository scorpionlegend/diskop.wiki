# API Design

This page records the API principles and the current interface sketch. It is
a proposal: Phase 1 of the [Roadmap](Roadmap) freezes the first public API.
The error model and the `ReadAt` trait are implemented (`src/error.rs`,
`src/io/read_at.rs`); the remaining interfaces are not.

## Principles

1. **Minimal surface.** Expose what consumers need and keep format internals
   private.
2. **Capabilities over monoliths.** Separate traits for block access, file
   trees, and archive indexes instead of one do-everything type.
3. **Explicit options.** Opening an image takes an options object with
   limits, an optional format override, and a backing-image resolver.
4. **Borrowed reads, owned metadata.** Read methods fill caller buffers;
   metadata types own their data and do not leak parser lifetimes.
5. **`u64` offsets and sizes.** `usize` only after bounds checks. Counts are
   validated before conversion.
6. **No panics for bad input.** Public methods return `Result`; documented
   panics are limited to programmer errors such as invalid buffer sizes.
7. **Non-exhaustive enums.** Error and format enums are `#[non_exhaustive]`
   so variants can be added without a breaking change.
8. **No foreign types in the public API.** Internal dependencies do not leak
   into signatures.

## Sketch

The following is illustrative, not final.

```rust
/// Random-access byte source. Object safe and thread safe.
pub trait ReadAt: Send + Sync {
    /// Total length in bytes, when known.
    fn len(&self) -> Option<u64>;

    /// Reads up to `buf.len()` bytes at `offset`.
    fn read_at(&self, offset: u64, buf: &mut [u8]) -> std::io::Result<usize>;

    fn is_empty(&self) -> bool {
        self.len() == Some(0)
    }

    /// Fills `buf`, retrying short reads and `Interrupted`.
    fn read_exact_at(&self, offset: u64, buf: &mut [u8]) -> std::io::Result<()> {
        // provided implementation
    }
}
```

### `ReadAt` decisions

- **Object safety:** required and tested. No generic methods, no associated
  types, `&self` receivers, and provided helpers. `Box<dyn ReadAt>`,
  `Arc<dyn ReadAt>`, and `&dyn ReadAt` work.
- **Short reads:** `read_at` may return fewer bytes than requested for any
  reason, not only at EOF. `read_exact_at` loops until the buffer is full,
  retries `Interrupted`, reports `UnexpectedEof` on early end, `InvalidInput`
  on offset overflow, and `InvalidData` if an implementation over-reports.
- **Length reporting:** `len` returns `Option<u64>`; `None` means unknown, not
  empty. `is_empty` is true only for a known zero length.
- **Thread safety:** `ReadAt: Send + Sync`. Reads take `&self`, so a single
  source can serve concurrent views; caching implementations must synchronize
  their own state.
- **No cursor:** the trait does not extend `Read + Seek`. A cursor adapter can
  be layered on top when needed.
- **File-backed source:** `FileSource::open`/`from_file` captures the file
  length at open and uses positional reads (`pread` on Unix, offset-based
  `NtReadFile` via `seek_read` on Windows). It is available on Windows and
  Unix, where positional I/O exists.
- **Memory-backed sources:** `ReadAt` is implemented for `&[u8]`, `Vec<u8>`,
  `Arc<[u8]>`, and `Arc<Vec<u8>>`; reads are bounds-checked copies. Because
  slices and vectors have inherent `len`/`is_empty` methods, use
  `ReadAt::len(&value)` when the trait result matters.
- **`PartitionBlockDevice`:** wraps a partition's absolute byte range and
  presents fixed-size logical sectors. Reads are clamped to the range and
  block LBAs are validated before translating to source offsets.

Open options and limits:

```rust
pub struct OpenOptions {
    pub format: Option<ImageFormat>,
    pub limits: Limits,
    pub sector_size: Option<u32>,
    pub backing: Option<Box<dyn BackingStore>>,
}

pub fn open(source: impl ReadAt + 'static, options: OpenOptions)
    -> Result<Image, Error>;
```

### `Limits`

`Limits` is a non-exhaustive, `Copy` configuration type with conservative
defaults. Start from `Limits::default()` and override fields. Struct literals
are blocked outside the crate by `#[non_exhaustive]`, but fields can be
mutated after construction.

| Field | Default | Bounds |
| --- | --- | --- |
| `max_metadata_bytes` | 64 MiB | one metadata structure or region |
| `max_allocation_bytes` | 64 MiB | one allocation |
| `max_total_allocation_bytes` | 256 MiB | one parse operation |
| `max_partition_entries` | 4096 | MBR primaries plus the EBR chain |
| `max_volumes` | 1024 | volumes per image |
| `max_directory_entries` | 100,000 | entries per directory |
| `max_directory_depth` | 64 | directory nesting depth |
| `max_image_indexes` | 1024 | archive indexes |
| `max_backing_chain_depth` | 8 | parent links |
| `max_decompression_ratio` | 128 | output/input per stream |
| `max_decompressed_bytes` | 4 GiB | output per stream |

A value of zero generally means "nothing allowed". Limits are a
denial-of-service control, not a correctness guarantee.

Capabilities:

```rust
pub trait Image: Send + Sync {
    fn metadata(&self) -> &ImageMetadata;

    fn format(&self) -> ImageFormat {
        self.metadata().format()
    }

    // Later phases, as defaulted capability accessors:
    // fn block_device(&self) -> Result<&dyn BlockDevice, Unsupported>;
    // fn file_tree(&self) -> Result<&dyn FileTree, Unsupported>;
}

pub trait BlockDevice: ReadAt {
    fn block_size(&self) -> u32;
    fn block_count(&self) -> u64;

    fn read_block(&self, lba: u64, buf: &mut [u8]) -> std::io::Result<()> {
        // validates block size, buffer length, and LBA range
    }
}

pub trait FileTree {
    fn root(&self) -> Result<ImageDir, Error>;
    fn open(&self, path: &ImagePath) -> Result<ImageFile, Error>;
}
```

### Image vocabulary

- `ImageFormat` is a non-exhaustive enum: `Raw`, `Iso9660`, `Udf`, `Wim`,
  `Esd`, `Vhd`, `Vhdx`, `Qcow2`. `Raw` covers both RAW and IMG; `name()` and
  `Display` provide human-readable names.
- `ImageMetadata` owns format-independent data: format, optional virtual
  size, optional sector size, and optional image count. `None` means "not
  applicable or not yet known". Fields are private with builders and getters,
  so metadata can grow without breaking callers.
- `Image` is object safe and `Send + Sync`. It exposes metadata and a
  `format()` convenience default.
- `Image` does not extend `ReadAt`: not every container is a flat byte
  address space (WIM is an archive), and block access is a capability, not a
  universal property.
- `BlockDevice` extends `ReadAt` with a non-zero block size and a block
  count. `read_block` validates the LBA and buffer length; this layer uses
  `std::io::Error`. RAW images implement it with a caller-selected block size
  (512 bytes by default), and trailing bytes shorter than a block remain
  readable as bytes.

### Partition model

```rust
pub enum PartitionScheme { Mbr, Gpt }

pub enum PartitionType {
    Mbr(u8),
    Gpt(Guid),
}

pub struct Partition {
    pub scheme: PartitionScheme,
    pub index: u32,            // one-based
    pub start_lba: u64,
    pub sector_count: u64,
    pub type_id: PartitionType,
    pub name: Option<String>,
    pub attributes: u64,       // GPT attributes; 0 for MBR
    pub flags: u8,             // MBR status byte; 0 for GPT
}
```

- LBAs are logical sectors of the device the table came from;
  `Partition::byte_range(sector_size)` converts with checked arithmetic.
- `Guid` is a canonical RFC 4122 value; `from_efi_bytes`/`to_efi_bytes`
  handle GPT's mixed-endian on-disk order.
- `Partition` is non-exhaustive: fields are read directly, construction is
  reserved for the library.
- `attributes` and `flags` are raw scheme-specific fields, so nothing from
  the on-disk entry is lost or silently reinterpreted.
- `Mbr::parse` reads the first 512-byte sector, validates the `0x55AA` boot
  signature, maps non-empty primary entries into `Partition`, and exposes a
  protective entry (`0xEE`) through `protective()`.
- `ebr::parse_chain` follows an extended partition's EBR list on a block
  device. Logical entries are made absolute, numbered from 5, bounded by the
  extended partition and the device, capped by
  `Limits::max_partition_entries`, and protected against loops.
- `GptHeader::parse` reads a header at an LBA, validates the `EFI PART`
  signature and header-size bounds, and exposes revision, CRCs, current and
  alternate LBAs, usable range, disk GUID, and entry-array geometry. Entry
  count and size are bounded by `Limits`.
- `GptHeader::parse_entries` reads the entry array entry by entry, skips
  empty entries, and maps each into `Partition` with the GPT type and unique
  GUIDs, absolute LBA range, attributes, and a UTF-16 name (invalid surrogates
  are replaced). It verifies the entry-array CRC32 before exposing entries;
  `GptHeader::parse` verifies the header CRC32 with the stored CRC field zeroed.
- `GptHeader::recover` inspects both LBA 1 and the last LBA. It prefers the
  primary, falls back to the backup only when primary parsing fails, reports
  `Consistent`, `PrimaryDamaged`, `BackupDamaged`, `BothDamaged`, or
  `Conflicting`, and includes each header's status.
- Logical sector size comes from `BlockDevice::block_size`. GPT header, entry
  array, and backup LBAs use that size; `Partition::byte_range` and
  `GptHeader::usable_byte_range` convert LBAs with checked arithmetic.
  MBR/EBR remain fixed to 512-byte legacy sectors.

### Detection

```rust
pub enum Detection {
    Unique(ImageFormat),
    Ambiguous(Vec<ImageFormat>),
    Unknown,
}

pub struct SignatureRegistry { /* ... */ }

impl SignatureRegistry {
    pub fn builtin() -> Self;
    pub fn empty() -> Self;
    pub fn register(&mut self, signature: Signature);
    pub fn probe<S: ReadAt + ?Sized>(&self, source: &S) -> Result<Detection>;
}

pub fn detect<S: ReadAt + ?Sized>(source: &S) -> Result<Detection>;
```

- Matching is fixed-offset magic probing; a match is evidence, not proof.
  Opening a container performs structural validation.
- Ambiguity is preserved in `Detection::Ambiguous` rather than resolved by an
  invented priority order. Candidate order follows registration order and is
  deduplicated.
- RAW is never inferred: it has no signature, so the caller selects it.
- `Offset::FromEnd` signatures require a source that reports its length.
- WIM and ESD share the WIM magic; ESD classification comes from metadata
  later, not from a separate signature.
- UDF is probed at the volume recognition sequence's NSR slots, so hybrid
  ISO/UDF images report both candidates.

Backing images are resolved by the caller:

```rust
pub trait BackingStore {
    fn open(&self, locator: &BackingLocator) -> Result<Box<dyn ReadAt>, Error>;
}
```

Volume discovery and enumeration uses a separate shared model: `VolumeSource`
identifies partition versus whole-disk origin, and `Volume` carries a scheme,
partition index, sector size, absolute byte range, and optional name.
`from_partitions` converts partition LBAs to bytes; `Volume::whole_disk`
provides the no-partition-table fallback. Filesystem parsing and mounting
remain outside Diskop.
    fn open(&self, locator: &BackingLocator) -> Result<Box<dyn ReadAt>, Error>;
}
```

This prevents a malicious image from causing Diskop to open arbitrary paths.
The application decides which backing files are acceptable and enforces its
own policy.

## Error model

Errors are categorized so callers can branch without string matching:

- **I/O** - the underlying source failed, with context.
- **Malformed image** - a structure is invalid, with format and offset.
- **Unsupported** - a valid feature Diskop does not implement (yet).
- **Limit exceeded** - a configured bound was hit, with requested/allowed.
- **Invalid argument** - caller error, such as an impossible sector size.

All errors implement `std::error::Error`, and display messages include the
operation and offset where relevant.

**Decision (Phase 1):** errors are hand-written with no error-derive
dependency. `Error` is a non-exhaustive enum with the variants `Io`,
`MalformedImage`, `Unsupported`, `LimitExceeded`, and `InvalidArgument`, and
`Result<T, E = Error>` defaults to the shared error. Constructors attach
context and optional offsets; the crate re-exports both types at its root.

## Paths

Image paths are not OS paths. They may be case-sensitive or not, use `/` or
`\`, contain non-UTF-8 names (ISO), or be UTF-16 (WIM). The API will define an
`ImagePath` type that preserves raw components and applies per-format
comparison rules. `std::path::Path` is only for host filesystem access.

## Metadata

Common metadata (virtual size, sector size, format, image count) lives in
`ImageMetadata`. Format-specific metadata is exposed through a
`#[non_exhaustive]` enum or dedicated capability accessors rather than by
leaking internal types.

## Open design questions

These require a written decision in Phase 1:

- **`dyn` versus generic sources.** `Box<dyn ReadAt>` keeps signatures small;
  generics avoid dispatch and enable inlining. A hybrid is likely: generic
  constructors, type-erased storage.
- **Format-specific metadata.** Closed non-exhaustive enum versus capability
  accessors.
- **Path representation.** Byte components with per-format rules versus a
  normalized Unicode path.
- **Resolved:** error handling is hand-written with no dependency (see the
  error model above); `ReadAt` is object safe with `Send + Sync` bounds,
  short-read semantics, and optional length reporting (see the decisions
  above); and detection preserves ambiguity in `Detection::Ambiguous` instead
  of choosing a layer.

## Stability

Before 1.0, the crate follows semantic versioning with the usual
pre-1.0 caveat: minor releases may break the API. Every breaking change is
recorded in the [Changelog](Changelog). After 1.0, the public API is stable and
deprecations are staged.
