# Technical Risks

Diskop's roadmap has a few genuinely hard parts. This page tracks them so that
they are visible early, assigned to a phase, and not discovered late. Likelihood
and impact are qualitative estimates.

## Risk register

| ID | Risk | Impact | Likelihood | Mitigation | Phase |
| --- | --- | --- | --- | --- | --- |
| R-01 | No suitable Pure Rust XPRESS/LZX/LZMS decoders for WIM/ESD | High | Medium-High | Research codecs early; allow audited dependencies; implement bounded decoders if needed; keep ESD investigational | 6 |
| R-02 | Encrypted ESD variants cannot be supported | Medium | Medium | Detect and reject explicitly; document the support matrix | 6 |
| R-03 | XML metadata parsing in WIM enables entity expansion or huge trees | High | Medium | Bounded parser, no external entities, size/depth limits | 6 |
| R-04 | UDF is large and variant-heavy | High | High | Read-only subset, explicit unsupported errors, real-media tests | 5 |
| R-05 | ISO/UDF authoring is complex and easy to get subtly wrong | High | High | Investigate only; separate writers; interoperability tests; bootable mastering kept separate | 8 |
| R-06 | VHDX dirty images need log replay | High | Medium | Decide read-only replay versus explicit rejection; test both paths | 3 |
| R-07 | QCOW2 feature sprawl (external data, snapshots, encryption, bitmaps) | Medium | High | Feature-bit gating; explicit rejection of unsupported features | 4 |
| R-08 | Backing chains enable path traversal, cycles, or unbounded depth | High (security) | Medium | Caller-provided resolver; cycle detection; depth limits | 3/4 |
| R-09 | Compression bombs exhaust memory or CPU | High | Medium | Streaming decode; output and ratio limits; per-chunk limits | 4/6 |
| R-10 | Real test fixtures are unavailable or not redistributable | Medium | High | Synthetic builders first; opt-in downloaded fixtures with checksums | All |
| R-11 | Missing Pure Rust crates for checksums, zstd, or codecs | Medium | Medium | Small in-house implementations where feasible; audited dependencies otherwise | 2/4/6 |
| R-12 | 4K-sector GPT and partition edge cases are mishandled | Medium | Medium | Explicit sector-size plumbing; synthetic 4K fixtures | 2 |
| R-13 | Platform positional I/O differences | Low | Low | Small OS shims; CI matrix; focused tests | 1 |
| R-14 | Directory trees cause unbounded memory use | High | Medium | Entry and depth limits; streaming traversal | 5/6 |
| R-15 | Pre-1.0 API churn discourages adoption | Low | Medium | Document instability; changelog; design review in Phase 1 | All |
| R-16 | WIM writing is disproportionately complex | High | High | Investigation only; expect defer or reject | 8 |
| R-17 | Bootable/hybrid ISO mastering is highly technical | High | High | Document as separate advanced capability; no promises | 8+ |
| R-18 | `diskop` crate name may be unavailable on crates.io | Low | Unknown | Check before publishing; rename only with explicit decision | 7 |

## Details of the highest risks

### R-01 - WIM/ESD compression

WIM supports multiple compression schemes, and ESD commonly uses solid LZMS.
A Pure Rust decoder for each format must be available, audited, and able to
stream with bounded memory. If a codec cannot be implemented or approved, WIM
support will be limited to uncompressed or supported-compression images, and
ESD will be marked unsupported. This is the single largest feasibility risk in
the read path.

### R-04 - UDF

UDF spans many revisions and media types, with VAT, sparing, metadata
partitions, and pseudo-overwrite semantics. The goal is a tested read-only
subset for common ISO/DVD/Blu-ray images, with explicit rejection of anything
not understood.

### R-06 - VHDX log replay

A dirty VHDX image may not reflect its latest state without replaying the log.
Diskop must either implement replay safely in memory (never writing the
source) or reject dirty images with a clear error. Both are defensible; the
decision must be documented and tested.

### R-08 - Backing chains

Differencing VHD/VHDX and QCOW2 backing files reference other images. Opening
paths found inside metadata would be a path-traversal vulnerability. The
caller-provided resolver design removes that class of bug, but cycles, depth,
and missing parents still need bounds and tests.

## Open decisions

- Error handling dependency (`thiserror` versus hand-written).
- Type-erased versus generic `ReadAt` sources.
- `Send + Sync` requirements on sources.
- Hybrid ISO/UDF detection result shape.
- Format-specific metadata representation.
- VHDX dirty-log behavior.
- WIM codec strategy.
- Whether `diskop` is available on crates.io.

Each decision is recorded when made, either in [API Design](API-Design), the
[Dependency Policy](Dependency-Policy), or the relevant roadmap phase.
