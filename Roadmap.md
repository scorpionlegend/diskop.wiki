# Development Roadmap

This roadmap is the project's plan of record. It is organized around working
functionality: each phase ends with something that can be demonstrated,
tested, and released. Tasks are tracked with checkboxes and updated as work
lands.

## Status legend

- `[ ]` Not started
- `[x]` Complete
- A phase marked **In progress** has at least one completed task but is not
  finished.
- A phase marked **Blocked** has an unresolved external or technical
  dependency.

## Phase overview

| Phase | Theme | Indicative effort | Status |
| --- | --- | --- | --- |
| 1 | Project Foundation | M | In progress |
| 2 | Partition and Volume Discovery | M | Not started |
| 3 | Virtual Disk Formats (VHD/VHDX) | L | Not started |
| 4 | QCOW2 Support | L | Not started |
| 5 | ISO and UDF Support | XL | Not started |
| 6 | WIM and ESD Support | XL | Not started |
| 7 | Integration and Hardening | L | Not started |
| 8 | Future Writing Capabilities | XL (investigation) | Not started |

Effort sizes are relative, not time estimates. Phases 3 and 4 are largely
independent of 5 and 6; after Phase 1, optical, virtual-disk, and WIM work can
proceed in parallel if contributors are available. Phase 7 happens after the
read-path work it hardens.

## Guiding principles

1. Each phase ships usable, tested functionality - not scaffolding.
2. Malformed-input handling is part of every phase, not a later cleanup.
3. No format is advertised until its read path is safe and documented.
4. Unsupported features are rejected explicitly.
5. Dependencies are approved per the [Dependency Policy](Dependency-Policy).
6. A phase is complete only when its acceptance criteria are met.

---

## Phase 1 - Project Foundation

**Status:** In progress (repository and crate foundation complete; core
abstractions and RAW support pending)

### Objectives

- Establish the crate structure and repository.
- Define shared error handling.
- Design the random-access `ReadAt` abstraction.
- Implement file-backed and memory-backed sources.
- Establish resource limits.
- Implement initial RAW image support.
- Implement format detection foundations.

### Planned features

- [x] Create the Cargo library crate and module skeleton.
- [x] Create the GitHub repository, MIT license, README, and `.gitignore`.
- [x] Set up CI for formatting, linting, tests (Windows/Linux/macOS), MSRV,
      and documentation.
- [x] Write `CONTRIBUTING.md`, issue templates, and PR template.
- [x] Publish the Wiki documentation structure and this roadmap.
- [x] Define the shared `Error` type and `Result` alias with context
      categories (I/O, malformed image, unsupported, limit exceeded, invalid
      argument).
- [x] Design and document the `ReadAt` trait: object safety, short-read
      semantics, length reporting, and thread-safety bounds.
- [x] Implement file-backed `ReadAt` using positional reads on Windows and
      Unix.
- [x] Implement memory-backed `ReadAt` for `&[u8]`, `Vec<u8>`, and shared
      buffers.
- [x] Implement a sub-range/limited adapter and a `read_exact_at` helper.
- [x] Define `Limits` with conservative defaults for metadata bytes,
      allocations, entries, recursion depth, backing-chain depth, and
      decompression.
- [ ] Define common `Image`, `ImageMetadata`, and `ImageFormat` vocabulary.
- [ ] Implement the RAW container: open, inspect, and block access.
- [ ] Implement detection foundations: signature registry, conservative
      probing, and explicit ambiguity results.
- [ ] Add synthetic fixture builders and `testdata/README.md` with the
      fixture policy.
- [ ] Add the first fuzz target covering detection and RAW reads.

### Technical considerations

- No `unsafe`; positional file reads use documented platform APIs behind safe
  wrappers.
- `ReadAt` uses `u64` offsets and `usize` lengths; all conversions are checked.
- Sparse files are supported naturally by the OS; reads of holes return
  zeroes.
- A zero-length source and reads at EOF must behave predictably.
- RAW has no signature: it is a fallback, never chosen over a recognized
  format unless the caller explicitly asks.
- Detection must not allocate from length fields before validating them.
- The error type must work without a dependency; `thiserror` is optional and
  subject to approval.

### Dependencies

- No previous phase.
- Rust standard library only for the core.
- Any error-derive or test dependency follows the
  [Dependency Policy](Dependency-Policy).

### Testing requirements

- Unit tests for adapters, bounds checks, and short-read behavior.
- Integration tests for file- and memory-backed sources.
- Cross-platform tests of positional reads.
- Malformed and truncated RAW sources.
- Boundary tests for zero length, EOF, and `u64` offsets.
- Immutability test for file sources.
- Fuzz target with a small seed corpus.

### Acceptance criteria

- [ ] `cargo test` passes on Windows, Linux, and macOS.
- [ ] A RAW image can be opened, inspected, and read through a block device.
- [ ] Detection returns an explicit ambiguity result rather than guessing.
- [ ] No panic occurs on the malformed corpus.
- [ ] All public items are documented and rustdoc passes with warnings denied.
- [ ] File sources are provably unmodified after reading.

### Completion status

- [ ] Phase 1 complete

---

## Phase 2 - Partition and Volume Discovery

**Status:** Not started

### Objectives

- Implement MBR parsing.
- Implement extended partition support.
- Implement GPT parsing.
- Introduce shared partition and volume models.
- Add malformed-input tests.

### Planned features

- [ ] Define the shared partition model: scheme, index, start LBA, sector
      count, type identifier, name, attributes, and flags.
- [ ] Parse MBR primary entries, boot signature, and protective MBR.
- [ ] Parse EBR chains with loop detection and a hard entry limit.
- [ ] Parse GPT headers: signature, revision, header size, CRC32, current and
      alternate LBA, usable range, entry count and size.
- [ ] Parse GPT entries: type GUID, unique GUID, first/last LBA, attributes,
      and UTF-16 name.
- [ ] Validate GPT entry-array CRC and header CRC.
- [ ] Use the backup GPT header when the primary is damaged, with explicit
      consistency reporting.
- [ ] Handle 512-byte and 4096-byte logical sectors.
- [ ] Introduce the shared volume model and volume enumeration.
- [ ] Provide a whole-disk volume when no partition table exists.
- [ ] Implement a partition-backed block device.
- [ ] Add synthetic MBR/EBR/GPT fixtures and malformed-input tests.

### Technical considerations

- MBR is defined around 512-byte sectors, while GPT uses the device's logical
  sector size; the API must not conflate them.
- CHS fields are legacy and ignored for addressing, but their presence is
  parsed for reporting.
- GPT GUIDs use mixed-endian encoding on disk; conversion is easy to get
  wrong and must be unit-tested.
- Extended partitions are containers: the EBR chain must not recurse
  unboundedly and must stay inside the extended partition.
- Overlapping or out-of-range partitions are possible in real images; report
  them without panicking.
- A hybrid MBR can expose the same region through both schemes; document how
  duplicates are handled.
- CRC32 needs a small, audited implementation (or an approved dependency).

### Dependencies

- Phase 1: `ReadAt`, limits, errors, block access.
- No dependency on any container format.

### Testing requirements

- Synthetic valid MBR, EBR chain, and GPT images.
- Corrupted CRCs, truncated tables, bogus counts, overlapping extents, and
  cyclic EBR chains.
- 4 KB sector GPT images.
- Protective and hybrid MBR cases.
- Boundary tests at the last LBA and against `u64` overflow.
- Cross-platform integration tests.

### Acceptance criteria

- [ ] Partitions are correctly enumerated for synthetic and real images.
- [ ] Malformed tables produce contextual errors, never panics.
- [ ] Entry counts and chain lengths are bounded by `Limits`.
- [ ] Volumes can be read through a partition-backed block device.
- [ ] MBR, EBR, and GPT code have malformed-input tests.

### Completion status

- [ ] Phase 2 complete

---

## Phase 3 - Virtual Disk Formats

**Status:** Not started

### Objectives

- Implement VHD reading.
- Implement VHDX reading.
- Add virtual block access.
- Handle backing-image dependencies where supported.

### Planned features

- [ ] Open fixed VHD images.
- [ ] Open dynamic VHD images (footer, dynamic header, BAT, sector bitmaps).
- [ ] Open differencing VHD images through a caller-provided backing
      resolver.
- [ ] Validate VHD footer checksum, disk type, geometry, and virtual size.
- [ ] Parse VHDX file identifier, headers, region table, and metadata items.
- [ ] Validate VHDX checksums and sequence numbers.
- [ ] Parse the VHDX BAT and block states (present, absent, zero, unmapped).
- [ ] Support VHDX 512-byte and 4 KB logical sectors.
- [ ] Handle VHDX differencing parent locators through the resolver.
- [ ] Decide and document VHDX log behavior: safe read-only replay or
      explicit rejection of dirty images.
- [ ] Expose virtual block access for both formats.
- [ ] Enforce backing-chain depth limits and cycle detection.
- [ ] Add synthetic fixed, dynamic, and differencing fixtures.

### Technical considerations

- VHD footer fields are big-endian; VHDX is little-endian. Mixing them up is a
  classic bug.
- Dynamic VHD stores a footer copy at the start as well as the end.
- VHDX has a 1 MB alignment model and a metadata region whose items include
  virtual size, logical/physical sector sizes, and parent locators.
- VHDX dirty images may need log replay; guessing is unacceptable.
- Backing locators are untrusted strings. Never open them directly; use the
  caller's `BackingStore`.
- Sparse and zero blocks must read as zeroes without allocating.
- Chains can be long or cyclic; both are bounded.

### Dependencies

- Phase 1: `ReadAt`, limits, errors, block access.
- Phase 2: partition/volume discovery over virtual disks (for integration).
- API decision on the backing resolver (Phase 1/3).

### Testing requirements

- Synthetic fixed, dynamic, and differencing VHD/VHDX images.
- Corrupted footers, checksums, BAT entries, and metadata.
- Truncated images and out-of-range block offsets.
- 4 KB VHDX sector images.
- Dirty-log images.
- Chain cycles and depth exhaustion.
- Cross-platform tests.

### Acceptance Criteria

- [ ] Block reads match the logical content for all synthetic variants.
- [ ] Malformed images are rejected without panics.
- [ ] No backing file is opened without the caller's resolver.
- [ ] Dirty-log behavior is documented and tested.
- [ ] Unsupported VHD/VHDX features return `Unsupported`.

### Completion status

- [ ] Phase 3 complete

---

## Phase 4 - QCOW2 Support

**Status:** Not started

### Objectives

- Implement QCOW2 metadata parsing.
- Implement virtual block access.
- Support appropriate QCOW2 versions.
- Add corruption and boundary tests.

### Planned features

- [ ] Parse and validate QCOW2 v2 and v3 headers.
- [ ] Respect compatible, autoclear, and incompatible feature bits; reject
      unknown incompatible features.
- [ ] Implement L1/L2 cluster translation.
- [ ] Handle unallocated clusters (read as zeroes) and zero clusters.
- [ ] Read compressed clusters (zlib first; zstd investigated).
- [ ] Open backing files through the caller-provided resolver.
- [ ] Support v3 extended L2 entries and subclusters.
- [ ] Handle or explicitly reject external data files.
- [ ] Expose snapshot metadata read-only (mounting snapshots may be deferred).
- [ ] Detect and explicitly reject encryption (legacy AES and LUKS).
- [ ] Expose block-device access.
- [ ] Add corrupt and boundary fixtures.

### Technical considerations

- `cluster_bits` is bounded (9-21); every shift and size derives from it.
- L2 entries encode host offsets with reserved bits; masking must be exact.
- Compressed clusters encode both host offset and compressed size; a
  decompression bomb is possible.
- Backing file names come from the image and are untrusted.
- Refcount tables are mainly for writers, but structural validation is still
  useful for detecting corruption.
- Feature bits are the format's compatibility contract: unknown incompatible
  bits mean "do not open".
- Dirty bitmaps and external data files are easy to misread if ignored.

### Dependencies

- Phase 1: `ReadAt`, limits, errors, block access.
- Phase 2 for partitioned QCOW2 images (integration).
- Backing resolver from Phase 3 or earlier.
- Compression dependency decision per policy.

### Testing requirements

- Synthetic v2 and v3 images with allocated, unallocated, zero, and
  compressed clusters.
- Corrupt L1/L2 tables, bogus cluster bits, truncated tables, and refcount
  inconsistencies.
- Compression bombs and invalid compressed offsets.
- Backing chains, cycles, and depth limits.
- Encryption rejection tests.
- Boundary tests around cluster and image sizes.
- Cross-platform tests.

### Acceptance criteria

- [ ] Reads match logical content for all supported variants.
- [ ] Unsupported features are rejected explicitly.
- [ ] No panic or unbounded allocation on corrupt images.
- [ ] Backing files are only opened through the resolver.
- [ ] v2 and v3 have documented support matrices.

### Completion status

- [ ] Phase 4 complete

---

## Phase 5 - ISO and UDF Support

**Status:** Not started

### Objectives

- Implement ISO 9660 reading.
- Add Joliet and Rock Ridge support where feasible.
- Implement UDF reading.
- Provide directory and file access.
- Investigate future ISO authoring.

### Planned features

**ISO 9660**

- [ ] Scan volume descriptors at sector 16 and validate identifiers.
- [ ] Parse the primary volume descriptor.
- [ ] Parse Joliet supplementary descriptors (UCS-2 names).
- [ ] Parse Rock Ridge SUSP entries (names, modes, symlinks where feasible).
- [ ] Parse path tables and directory records.
- [ ] Traverse directories and read files.
- [ ] Support multi-extent files; explicitly reject unsupported
      interleaving.
- [ ] Support ISO 9660:1999 where practical.
- [ ] Read El Torito boot catalog metadata (read only).

**UDF**

- [ ] Detect the volume recognition sequence (`BEA01`, `NSR02`/`NSR03`,
      `TEA01`).
- [ ] Parse anchor volume descriptor pointers and main/reserve descriptor
      sequences.
- [ ] Parse partition and logical volume descriptors.
- [ ] Parse file set descriptors, file entries, and allocation descriptors.
- [ ] Traverse directories and read files.
- [ ] Handle VAT, sparing, and metadata partitions as required by real media.
- [ ] Explicitly reject unsupported revisions or structures.

**Shared**

- [ ] Handle hybrid ISO/UDF images with an explicit layer selection.
- [ ] Add directory-cycle and depth protection.
- [ ] Investigate ISO authoring feasibility and document the result.

### Technical considerations

- ISO 9660 sectors are 2048 bytes; UDF can use different block sizes.
- Character sets differ: ASCII, UCS-2 (Joliet), raw bytes (Rock Ridge),
  CS0/CS1/CS2 compressed Unicode (UDF).
- Rock Ridge symbolics and special files must not escape the image or the
  host filesystem.
- Directory records can reference the same extents; cycle detection is
  mandatory.
- Multi-session and hybrid images are common in the wild.
- UDF is huge; a documented read-only subset is the goal.
- Authoring is a separate capability with its own validation and layout work.

### Dependencies

- Phase 1: I/O, limits, errors.
- Phase 2: volumes and block devices for partitioned optical images.
- Phase 3/4 optionally: ISO inside VHD/QCOW2.

### Testing requirements

- Synthetic minimal ISO 9660 and UDF images with nested directories and
  files.
- Joliet and Rock Ridge name tests, including non-UTF-8 names.
- Hybrid ISO/UDF images.
- Malformed descriptors, cyclic directories, bogus extents, and huge counts.
- Large-file streaming tests.
- Real, freely licensed ISO images where available.
- Cross-platform tests.

### Acceptance criteria

- [ ] Directory traversal and file reads work for synthetic and real images.
- [ ] Unsupported structures return `Unsupported`, not garbage.
- [ ] Path handling is safe and format-correct.
- [ ] Depth, entry, and memory limits are enforced.
- [ ] ISO/UDF support matrices are documented.

### Completion status

- [ ] Phase 5 complete

---

## Phase 6 - WIM and ESD Support

**Status:** Not started

### Objectives

- Implement WIM metadata parsing.
- Support image indexes.
- Implement read-only directory and file access.
- Investigate compression support.
- Support ESD where technically feasible.
- Evaluate the complexity of future WIM writing.

### Planned features

- [ ] Parse the WIM header and validate magic, size, versions, flags, chunk
      size, part numbers, and image count.
- [ ] Parse the resource table and XML metadata safely.
- [ ] Parse per-image metadata and directory entries.
- [ ] Enumerate image indexes and expose basic image metadata.
- [ ] Traverse directories and extract files read-only.
- [ ] Implement XPRESS decompression in Pure Rust (or approve a dependency).
- [ ] Implement LZX decompression in Pure Rust (or approve a dependency).
- [ ] Research LZMS/solid decompression for ESD.
- [ ] Validate the integrity table when present.
- [ ] Investigate split WIM (`.swm`) support.
- [ ] Classify ESD files and reject encrypted variants explicitly.
- [ ] Document WIM writing feasibility without implementing it.

### Technical considerations

- WIM compression is the main technical risk. XPRESS/LZX/LZMS decoders must
  be Pure Rust, audited, and streaming.
- XML metadata must not allow entity expansion or external entities; use a
  bounded parser.
- File names are UTF-16 and comparison is case-insensitive by format rules.
- Directory entries may include security descriptors, reparse points, hard
  links, and alternate data streams; extraction scope must be explicit.
- Solid resources (ESD) can expand one chunk into many files; decompression
  limits are critical.
- Resource offsets are 64-bit and may point anywhere; validate against the
  file size.
- Split WIMs reference other parts; handle missing parts explicitly.

### Dependencies

- Phase 1: I/O, limits, errors.
- Phase 2: not required unless a WIM is inside a partitioned image.
- Dependency approval for codecs and an XML parser (or hand-written bounded
  parser).

### Testing requirements

- Synthetic WIM fixtures for each supported compression type.
- Malformed headers, resource tables, directory entries, and XML.
- Compression bombs and truncated streams.
- Deep and cyclic directory structures.
- Case-insensitive path lookup tests.
- ESD classification and rejection tests.
- Cross-platform tests.

### Acceptance criteria

- [ ] Image indexes and directory listings work for supported WIMs.
- [ ] File extraction matches reference content.
- [ ] Compression support is documented per codec.
- [ ] ESD support is either working or explicitly marked unsupported.
- [ ] Memory stays bounded for solid archives.

### Completion status

- [ ] Phase 6 complete

---

## Phase 7 - Integration and Hardening

**Status:** Not started

### Objectives

- Complete API consistency work.
- Improve error reporting.
- Expand malformed-image testing.
- Add fuzz testing.
- Test Windows, Linux, and macOS.
- Verify bounded-memory behavior.
- Review dependency compliance.
- Prepare the first stable release.

### Planned features

- [ ] Audit the public API for naming, capability, and error consistency.
- [ ] Improve error context and documentation.
- [ ] Expand the malformed-image corpus across all formats.
- [ ] Add fuzz targets for every parser entry point and run long campaigns.
- [ ] Verify the CI matrix on Windows, Linux, and macOS.
- [ ] Verify bounded-memory behavior on huge and sparse images.
- [ ] Run a dependency compliance review (licenses, native code, advisories).
- [ ] Add benchmarks and record baseline results.
- [ ] Complete rustdoc and Wiki coverage for every public item.
- [ ] Perform a security review of the read path.
- [ ] Resolve API deprecations and finalize semver policy.
- [ ] Prepare the release checklist and the first stable release.

### Technical considerations

- Real-world images expose quirks that synthetic fixtures miss.
- Fuzzing needs time and a corpus; short smoke runs are not enough for a
  release claim.
- Memory verification must use adversarial metadata, not just large files.
- A 1.0 release is a compatibility promise; anything uncertain should stay
  0.x.
- Crates.io name availability and metadata must be confirmed before
  publishing.

### Dependencies

- Phases 1-6 (at least the formats included in the release).
- All dependency decisions resolved.

### Testing requirements

- Full cross-platform matrix.
- Long fuzz campaigns with no crashes or hangs.
- Memory tests for every format.
- Immutability tests across all fixtures.
- Documentation build with warnings denied.
- Dependency audit and advisory check.

### Acceptance criteria

- [ ] All implemented formats pass their documented support matrix.
- [ ] No known panics, hangs, or unbounded allocations on the corpus.
- [ ] Fuzz targets have run for the agreed release threshold.
- [ ] Dependencies pass the policy checks.
- [ ] Documentation is complete.
- [ ] The release checklist is signed off.

### Completion status

- [ ] Phase 7 complete

---

## Phase 8 - Future Writing Capabilities

**Status:** Not started - investigation only. Nothing here is promised.

### Objectives

Investigate and plan writing support, deciding independently per format
whether it is feasible, correct, and safe in Pure Rust.

### Planned investigations

- [ ] ISO creation.
- [ ] UDF creation.
- [ ] Fixed VHD creation.
- [ ] Dynamic VHD creation.
- [ ] VHDX creation.
- [ ] QCOW2 creation.
- [ ] WIM creation and modification.
- [ ] Document bootable ISO mastering as a separate advanced capability
      ([Bootable ISO Mastering](Bootable-ISO-Mastering)).

Each investigation ends with one of: **implement**, **defer**, or **reject**,
with the reasoning recorded here.

### Technical considerations

- Writers are separate code paths with separate validation; reading code must
  never gain write side effects.
- Output should be atomic: write to a temporary file and rename on success.
- Source images are never modified in place.
- Round-trip tests (write then read) are necessary but not sufficient; compare
  against independent references.
- Sparse output, determinism, and performance are design choices per format.
- WIM modification is the hardest; ISO/UDF mastering is complex; VHD/QCOW2
  creation is the most tractable.
- Writing to physical disks or USB drives remains out of scope.

### Dependencies

- Phase 7: stable read paths and API.
- Separate design documents for each writer.

### Testing requirements

- Round-trip tests.
- Independent validation of produced images (external tools only in test
  environments, never in library functionality).
- Malformed-output prevention and atomicity tests.
- Cross-platform tests.
- Interoperability tests with real consumers.

### Acceptance criteria

- [ ] Each format has an explicit implement/defer/reject decision.
- [ ] Any implemented writer passes round-trip and interoperability tests.
- [ ] Documentation states exactly which write operations are supported.

### Completion status

- [ ] Phase 8 decisions complete

---

## Definition of done

A roadmap task is done only when:

- code is merged and CI is green;
- tests cover valid, malformed, and boundary cases;
- public items are documented;
- the Wiki and changelog are updated;
- the checkbox here is checked with a link to the change.
