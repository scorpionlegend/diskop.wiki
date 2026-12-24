# Testing Strategy

Diskop parses untrusted binary data, so tests are not an afterthought: they are the evidence that the safety claims are true. This strategy is established before implementation and applies to every roadmap phase.

## Principles

- **No silent skips.** A missing fixture or unsupported capability must fail loudly or assert an explicit error - never quietly pass.
- **Malformed input is a first-class test class**, not an edge case.
- **Deterministic.** Fixtures are fixed; generated data uses fixed seeds.
- **Licensed.** No test image is committed unless its license allows it.
- **Reproducible.** Any failure can be reproduced from the repository plus documented external fixtures.
- **Layered.** Fast unit tests, slower integration tests, and separate fuzz/benchmark jobs.

## Test levels

### Unit tests

Live next to the code in `#[cfg(test)]` modules. They cover:

- checked arithmetic and LBA conversions;
- field decoding and endianness;
- structure validation and error variants;
- table iteration with malformed counts;
- boundary conditions for every length/offset check.

### Integration tests

Live in `tests/` and use only the public API. They open synthetic and real fixtures, traverse images, enumerate partitions and volumes, and assert behavior end to end.

### Documentation tests

Every public example in rustdoc is compiled and run. Examples must be small and must not require external fixtures.

### Property-based tests

Pending dependency approval (see [Dependency Policy](Dependency-Policy)), properties include:

- parsing any byte slice never panics;
- sub-range sources never read outside their range;
- block-device reads always return exactly the requested valid range or a clear error;
- future writer/reader round trips reproduce the original logical content.

### Fuzzing

Every parser entry point gets a `cargo-fuzz` target:

- detection;
- MBR/EBR/GPT;
- each container header and directory parser;
- decompression wrappers.

Crashes and hangs become regression fixtures. The first target,
`detect_raw`, covers detection and RAW byte/block reads; see `fuzz/README.md`.
Fuzzing runs on nightly locally and is not yet required in CI.

## Fixtures

### Synthetic fixtures

Preferred for unit and malformed tests. Shared builders live in
`tests/common/mod.rs` and construct minimal MBR, GPT, ISO 9660, UDF, VHD,
VHDX, QCOW2, and WIM structures in memory or in temporary files. They are
reviewable, tiny, and license-free. Committed fixtures follow
`testdata/README.md`.

### Real-world fixtures

Small, self-created or freely licensed images may be committed under `testdata/`. Large images are downloaded by an opt-in script with a pinned URL and checksum, and are never required for the default test suite.

Rules:

- Record the origin, license, and checksum of every fixture in `testdata/README.md`.
- Do not commit proprietary Windows installation media or anything whose license forbids redistribution.
- Generated fixtures document the exact tool and version used (tools are used to *create* fixtures, never by the library).

### Malformed fixtures

Derived from valid fixtures by:

- truncating at every structural boundary;
- flipping bits in headers and tables;
- setting counts, offsets, and lengths to zero, one, and `u64::MAX`;
- overlapping or cyclic extents;
- compression bombs;
`tests/partition_tables.rs` exercises synthetic MBR, EBR, and GPT layouts,
including boot-signature corruption, missing EBR signatures, GPT entry-array
truncation, and entry-CRC corruption.

`tests/malformed.rs` builds a deterministic corpus from truncations, bit
flips, extreme offsets, and pseudo-random inputs, then drives detection, RAW
reads, block access, and sub-range views over it. Any panic fails the test.

## Boundary and overflow tests

Every field that becomes an index, offset, length, or allocation is tested with:

- zero;
- one;
- the maximum valid value;
- maximum plus one;
- `u64::MAX` and values that overflow when multiplied by sector or block size.

## No-silent-skip policy

- A test that needs a fixture fails with a clear message if the fixture is absent.
- `#[ignore]` is allowed only with a linked issue and a reason string; CI reports ignored tests.
- A capability that is not implemented must be tested to return `Unsupported`, not to be skipped.
- Platform-specific tests use `cfg` only for genuine platform differences, and the macOS/Linux/Windows matrix covers them.

## Cross-platform testing

CI runs the test suite on Windows, Linux, and macOS. Platform-specific file I/O (positional reads, sparse files) has dedicated tests on each platform.

## Memory usage tests

A test-only counting global allocator records peak allocated bytes. Parser tests run under a configured `Limits` and assert that peak usage stays below the expected bound. Tests that share a global allocator run serially. Large-image streaming tests assert that memory does not scale with image size.

## Source-image immutability

Every fixture-reading test computes a content digest before and after the operation and asserts equality. File sources are opened read-only. This proves that inspection and reading never modify the image.

## Coverage and quality gates

- CI requires formatting, Clippy with warnings denied, tests on all three platforms, MSRV build, and rustdoc with warnings denied.
- Coverage is tracked with `cargo-llvm-cov` for visibility. Parsers are expected to have high branch coverage, especially on error paths; coverage numbers are not gamed.
- Every bug fix includes a regression test.
- Every new format parser includes malformed-input tests before it is marked complete.

## CI stages

| Stage | Trigger | Required |
| --- | --- | --- |
| Formatting | Every push/PR | Yes |
| Clippy | Every push/PR | Yes |
| Tests (Windows/Linux/macOS) | Every push/PR | Yes |
| MSRV build | Every push/PR | Yes |
| Documentation | Every push/PR | Yes |
| Fuzz smoke | Nightly/manual | No (initially) |
| Dependency audit | When dependencies exist | Yes |

## Benchmarks

Performance and memory benchmarks live in `benches/` once real parsers exist. They compare against previous results but are not a merge gate until the format is stable.
