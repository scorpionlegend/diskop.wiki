# Architecture

Diskop is organized as a set of small layers around one core idea: all image
access is random-access byte access over a bounded, validated source. Format
parsers, partition tables, volumes, and block devices sit above that core and
never reach around it.

The interfaces sketched here are proposals. They are refined and frozen
during Phase 1 of the [Roadmap](Roadmap); see [API Design](API-Design) for the
current sketch.

## Design principles

1. **One byte-access abstraction.** Everything reads through `ReadAt`.
2. **Capabilities, not a mega-trait.** A WIM has file access; a VHD has block
   access; an ISO has both file access and block access. Each format exposes
   only what it genuinely supports.
3. **No hidden I/O.** Backing files are resolved by the caller, never by
   opening paths found inside image metadata.
4. **Bounded by construction.** Every parser receives `Limits` and checks
   counts, sizes, depths, and compression ratios before allocating.
5. **Errors carry context.** Operation, offset, length, and cause where known.
6. **Read-only first.** The read path never writes to its source.
7. **Platform code is isolated.** Cross-platform logic stays OS-agnostic.

## Layers

```text
┌─────────────────────────────────────────────────────────────┐
│ Consumer: Rust application or library                       │
├─────────────────────────────────────────────────────────────┤
│ Public API: image, volume, partition, containers             │
│   capability traits: BlockDevice, FileTree, Archive, ...     │
├─────────────────────────────────────────────────────────────┤
│ Format implementations: RAW, ISO, UDF, WIM, ESD, VHD,       │
│ VHDX, QCOW2                                                 │
├─────────────────────────────────────────────────────────────┤
│ Disk structure: partition (MBR/EBR/GPT), volume, block       │
├─────────────────────────────────────────────────────────────┤
│ Core: io (ReadAt), detect, image model, limits, error        │
├─────────────────────────────────────────────────────────────┤
│ Platform shims: file I/O only (Windows / Unix)               │
└─────────────────────────────────────────────────────────────┘
```

Dependencies point downward. A container may depend on `io`, `limits`,
`error`, and the common `image` model. It must not depend on another container
implementation. Partition parsing must not depend on ISO or WIM code.

## Core abstractions

### `ReadAt` - random-access byte source

The universal source abstraction:

- offsets are `u64`, lengths are `usize`;
- reads take `&self`, so multiple views can share one source;
- the trait is object safe and requires `Send + Sync`, so sources can be
  type-erased and shared across threads;
- short reads are possible by contract; `read_exact_at` fills buffers and
  retries interrupted operations;
- length reporting is optional (`Option<u64>`): unknown is not empty;
- sub-range, buffered, and limited adapters wrap other sources.

The file-backed implementation (`FileSource`) uses positional reads:
`pread` on Unix and offset-based `NtReadFile` on Windows. That is the only
platform-specific code in the core. Memory-backed sources are implemented for
`&[u8]`, `Vec<u8>`, and shared `Arc` buffers. The `SubRange` adapter provides
validated, clamped sub-range views; buffered adapters are planned.

### `Image` - an opened container

An image describes what a container is and provides access to its contents:

- format identity and metadata through `ImageMetadata`;
- logical size and sector geometry where applicable;
- optional capabilities (block device, file tree, image indexes) added as
  separate traits.

The `Image` trait itself is small: `metadata()` plus a default `format()`. It
does not extend `ReadAt`, because not every container is a flat byte address
space.

### `BlockDevice` - virtual block access

A flat sequence of fixed-size blocks over an image or partition.
`BlockDevice` extends `ReadAt` with a non-zero block size and a block count;
`read_block` validates the LBA and buffer length. `RawImage` implements it;
`PartitionBlockDevice` wraps one partition's absolute byte range and translates
logical block addresses with its explicit sector size.
`BlockDevice` extends `ReadAt` with a non-zero block size and a block count;
`read_block` translates a logical block address into a byte range and
validates the buffer length and address before reading. `RawImage` implements
it; partition-backed devices are planned.

### `PartitionTable` and `Volume`

Partition parsing produces the shared `Partition` model (scheme, one-based
index, LBA range, type identifier, name, GPT attributes, and MBR flags) for
MBR (including extended partitions) and GPT. A volume is the usable region
described by a partition or by container metadata; it carries a byte range,
sector size, and optional filesystem hint. Volume enumeration is how callers
discover what can be mounted or passed to a filesystem library. The MBR
primary-entry, EBR chain, GPT header, and GPT entry readers are implemented;
volume enumeration is planned.

### Capability traits

Rather than forcing every format into one interface, Diskop composes
capabilities:

| Capability | Meaning | Example formats |
| --- | --- | --- |
| Block access | Fixed-size logical blocks | RAW, VHD, VHDX, QCOW2 |
| Partition table | MBR/GPT structures at an offset | RAW, VHD, VHDX, QCOW2 |
| File tree | Directories and files | ISO, UDF, WIM |
| Archive indexes | Named images inside a container | WIM, ESD |

A consumer asks for the capability it needs and gets a clear error when the
format does not provide it.

## Data flow

Opening a virtual disk image:

```text
File ──► ReadAt ──► detect ──► VHDX container ──► BlockDevice
                                                        │
                                                        ▼
                                              MBR/GPT partition table
                                                        │
                                                        ▼
                                             volumes ──► filesystem library
```

Opening an optical image:

```text
File ──► ReadAt ──► detect ──► ISO/UDF container ──► FileTree
                                      │
                                      └──► BlockDevice / boot metadata
```

## Backing images and chains

VHD differencing disks, VHDX differencing disks, and QCOW2 backing files
reference other images. Diskop will not open arbitrary filesystem paths found
in image metadata. Instead the caller supplies a resolver or provider that
maps a backing identifier to another opened source. This prevents path
traversal and surprise I/O, and it lets applications enforce their own policy.

Chains are bounded by `Limits::max_backing_chain_depth` and must be checked
for cycles.

## Cross-cutting concerns

- **Errors** - a shared error type with categories (I/O, malformed image,
  unsupported feature, limit exceeded, invalid argument) and context.
- **Limits** - one configuration object threaded through every parser.
- **Detection** - conservative probes that never prefer a guess over an
  explicit `Unique`, `Ambiguous`, or `Unknown` result.
- **Documentation** - every public item is documented; format quirks are
  recorded in this Wiki.

## Read and write separation

The read path is the only path in scope now. Future writers must be separate
implementations with their own validation and tests; reading code must never
gain write side effects. See the [Roadmap](Roadmap) Phase 8.
