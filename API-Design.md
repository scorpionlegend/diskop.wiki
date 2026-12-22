# API Design

This page records the API principles and the current interface sketch. It is
a proposal: Phase 1 of the [Roadmap](Roadmap) freezes the first public API.
The error model is implemented (`src/error.rs`); the remaining interfaces are
not.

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
/// Random-access byte source.
pub trait ReadAt {
    /// Total length in bytes, when known.
    fn len(&self) -> Option<u64>;

    /// Reads up to `buf.len()` bytes at `offset`.
    fn read_at(&self, offset: u64, buf: &mut [u8]) -> std::io::Result<usize>;

    fn is_empty(&self) -> bool {
        self.len() == Some(0)
    }
}
```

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

Capabilities:

```rust
pub trait Image {
    fn format(&self) -> ImageFormat;
    fn metadata(&self) -> &ImageMetadata;

    fn block_device(&self) -> Result<&dyn BlockDevice, Unsupported>;
    fn file_tree(&self) -> Result<&dyn FileTree, Unsupported>;
}

pub trait BlockDevice {
    fn block_size(&self) -> u32;
    fn block_count(&self) -> u64;
    fn read_block(&self, lba: u64, buf: &mut [u8]) -> Result<(), Error>;
}

pub trait FileTree {
    fn root(&self) -> Result<ImageDir, Error>;
    fn open(&self, path: &ImagePath) -> Result<ImageFile, Error>;
}
```

Backing images are resolved by the caller:

```rust
pub trait BackingStore {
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
- **`Send + Sync` bounds.** Should `ReadAt` require them so `Image` is
  thread-safe? Most sources can satisfy them, but the bound restricts custom
  implementations.
- **Hybrid ISO/UDF detection.** Return a set of layers, a primary format plus
  alternatives, or require an explicit override?
- **Format-specific metadata.** Closed non-exhaustive enum versus capability
  accessors.
- **Path representation.** Byte components with per-format rules versus a
  normalized Unicode path.
- **Short-read semantics.** Whether `read_at` must fill the buffer unless EOF
  or may return short reads at any time. The safer contract is "may return
  short reads"; helpers provide exact reads.
- **Resolved:** error handling is hand-written with no dependency (see the
  error model above).

## Stability

Before 1.0, the crate follows semantic versioning with the usual
pre-1.0 caveat: minor releases may break the API. Every breaking change is
recorded in the [Changelog](Changelog). After 1.0, the public API is stable and
deprecations are staged.
