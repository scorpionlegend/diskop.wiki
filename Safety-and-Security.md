# Safety and Security

Diskop parses files that may be attacker-controlled. A disk image is a complex binary structure with offsets, counts, tables, compression, and nested references - every one of which is a potential memory-safety or denial-of-service vector. This page defines the threat model and the rules that every parser must follow.

## Threat model

An attacker can supply:

- truncated, oversized, or sparse images;
- crafted offsets, lengths, counts, and table entries;
- cyclic or deeply nested backing chains and directory trees;
- compression bombs;
- malformed text encodings and path names;
- images that claim unsupported features to trigger bad fallbacks.

The attacker's goals could be a panic (denial of service), unbounded memory or CPU use, reading outside the intended image, or tricking Diskop into opening unintended host files.

## Guarantees and rules

### Memory safety

- The crate forbids `unsafe` code (`unsafe_code = "forbid"`).
- Parsers use safe slices and checked conversions only.
- No dependency may introduce unreviewed native code.

### Bounds and arithmetic

- Every offset and length is validated against the real source length before use.
- Additions and multiplications use `checked_add`, `checked_mul`, and `try_from`.
- LBA-to-byte conversions are checked.
- Reads never trust a length field without checking it against the remaining input.
- Zero-length and wraparound cases are tested explicitly.

### Bounded resources

All parsers receive `Limits` and enforce:

- maximum metadata bytes read;
- maximum single allocation and total tracked allocation;
- maximum partition entries, volumes, directory entries, and image indexes;
- maximum directory depth and backing-chain depth;
- maximum decompression ratio and decompressed bytes;
- maximum open backing images (bounded by the chain-depth limit).

No allocation is sized directly from an untrusted field. Grow incrementally or check against a limit first.

### No panics on untrusted input

- No `unwrap` or `expect` on parsed values.
- No slice indexing that depends on untrusted offsets; use `get`.
- No arithmetic that can overflow in debug or release.
- `debug_assert!` is for internal invariants only, never for input validation.
- Fuzzing is the backstop: any panic on an image is a bug.

### No unbounded loops

Every loop over untrusted structures must make validated progress or be bounded by a limit. Cycle detection is mandatory for backing chains and directory references.

### No hidden I/O

- Backing images are opened only through a caller-provided `BackingStore`.
- Paths inside image metadata are never passed to `std::fs` directly.
- No external processes, shells, or network access.

### Read-only

- The read API exposes no write methods and never mutates the source.
- File sources are opened read-only.
- Tests hash fixtures before and after every read operation to prove immutability.

### Errors, not guesses

- Malformed structures return contextual errors with format and offset.
- Unsupported features are reported explicitly rather than silently interpreted as something else.
- Ambiguous detection returns an error or a set of candidates, never a silent guess.

### Text and paths

- File names are untrusted byte sequences. No lossy conversion is used for lookup.
- Displaying paths escapes control characters and truncates long values.
- Comparisons follow each format's documented rules, not host OS rules.

### Compression

- Decompression is streaming and bounded by both output size and ratio.
- Codec errors become image errors, never panics.
- Solid archives are treated as especially risky because one chunk can expand into many files.

## Denial-of-service expectations

Diskop cannot guarantee termination in a fixed time for adversarial but valid images. It can guarantee bounded memory and no panics, and it exposes limits so callers can bound work. Applications that need hard timeouts should enforce them at a higher level.

## Supply chain

Dependencies follow the [Dependency Policy](Dependency-Policy). CI runs formatting, linting, tests, and documentation checks; dependency advisory checks are added when dependencies appear.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting for the repository rather than a public issue. Include a minimal reproducer, the affected version, and the observed impact. See the repository's `SECURITY.md` for the current policy.

## Verification

- Unit tests for every bounds check.
- Malformed-image integration tests.
- Fuzzing of every parser entry point.
- Memory-usage tests with adversarial metadata.
- Cross-platform CI.
- Review checklist in every parser pull request.
