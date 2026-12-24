# Changelog

Notable changes to Diskop. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Shared `Error` type and `Result` alias with contextual categories (I/O,
  malformed image, unsupported, limit exceeded, invalid argument), optional
  offsets, and no external dependencies.
- `ReadAt` random-access byte-source trait: object safe, `Send + Sync`,
  optional length reporting, short-read semantics, and the
  `read_exact_at`/`is_empty` helpers.
- File-backed `ReadAt` source (`FileSource`) using positional reads on Windows
  and Unix, with a length captured at open and cross-platform tests.
- Memory-backed `ReadAt` implementations for `&[u8]`, `Vec<u8>`, `Arc<[u8]>`,
  and `Arc<Vec<u8>>`.
- Sub-range/limited `ReadAt` adapter (`SubRange`) with validated ranges,
  clamped reads, nested composition, and object-safe use.
- Configurable `Limits` with conservative defaults for metadata bytes,
  allocations, entries, recursion depth, backing-chain depth, and
  decompression.
- Common image vocabulary: `ImageFormat`, `ImageMetadata`, and the
  object-safe `Image` trait.
- RAW/IMG container (`RawImage`) with metadata inspection, byte access, and
  block access, plus the object-safe `BlockDevice` capability trait.
- Format detection foundations: fixed-offset signature registry, built-in
  WIM/VHD/VHDX/QCOW2/ISO 9660/UDF probes, conservative probing, and explicit
  `Detection::{Unique, Ambiguous, Unknown}` results.
- Shared synthetic partition-table fixtures and malformed-input tests for MBR,
  EBR chains, GPT headers, GPT entries, and CRC corruption.
- First fuzz target (`detect_raw`) covering signature detection and RAW byte
  and block reads, in a separate, pinned fuzz harness.
- Deterministic malformed-input corpus covering detection, RAW reads, block
  access, and sub-range views.
- Shared partition model (`Partition`, `PartitionScheme`, `PartitionType`)
  with a canonical GPT `Guid` and checked byte-range conversion.
- MBR parser (`Mbr`) for primary entries, boot-signature validation, and
  protective-MBR detection.
- EBR chain parser for extended partitions with absolute logical LBAs, loop
  detection, extended-range bounds, and `Limits` enforcement.
- GPT header parser (`GptHeader`) for signature, revision, size, CRCs, LBAs,
  usable range, disk GUID, and entry-array geometry with `Limits` checks.
- GPT partition entry parsing with type and unique GUIDs, absolute LBA
  ranges, attributes, and UTF-16 names; the shared partition model now carries
  an optional unique identifier.
- Pure Rust GPT CRC32-IEEE validation for both headers and entry arrays.
- GPT primary/backup reconciliation with explicit source, consistency, and
  damaged-header reporting.
- Shared partition and volume models; volume enumeration converts partitions
  to absolute byte ranges and supports a whole-disk fallback.
- Partition-backed block device (`PartitionBlockDevice`) with sector-size
  translation, range clamping, source-bound validation, and block-LBA checks.
- Fixed VHD container (`VhdImage`) with footer parsing, checksum validation,
  virtual-size metadata, 512-byte block access, and explicit dynamic rejection.
- Dynamic VHD reading with footer/header validation, BAT mapping, sector
  bitmap allocation, and read-only block access.
- Partition parsing compatibility tests for 512-byte and 4096-byte logical
  sectors, including GPT header LBAs and usable-byte ranges.
- Initial Rust library crate `diskop` with the modular skeleton: `io`,
  `detect`, `image`, `block`, `partition`, `volume`, `containers`, `error`,
  `limits`.
- Public GitHub repository at <https://github.com/scorpionlegend/diskop>.
- MIT license.
- README, `.gitignore`, and Cargo metadata.
- CI workflow: formatting, Clippy, tests on Windows/Linux/macOS, MSRV build,
  and documentation.
- Contributor documentation: `CONTRIBUTING.md`, issue templates, pull request
  template, and `SECURITY.md`.
- Project Wiki with the documentation structure, format matrix, API design,
  dependency policy, safety model, testing strategy, risk register, and
  phased roadmap.
- Roadmap with tracked checkboxes for Phases 1-8.

### Notes

- No image-format parsers are implemented yet. The crate is a documented
  skeleton.
- Version 0.1.0 has not been released or published.

## [0.1.0] - unreleased

Initial development version. See the Unreleased section.
