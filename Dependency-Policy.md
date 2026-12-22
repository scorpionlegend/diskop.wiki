# Dependency Policy

Diskop is Pure Rust. Dependencies are a privilege, not a default. The goal is
not "zero dependencies at any cost" but a small, audited set whose licenses,
platform requirements, and maintenance status are understood.

## Baseline

- The default build has **zero runtime dependencies** until one is justified.
- A dependency must be necessary, well-maintained, widely used, and Pure Rust.
- Dev-dependencies are audited too, but tooling that is never linked into the
  library (fuzzing harnesses, benchmark tools) is treated separately. For
  example, the fuzz harness may use libFuzzer, which is C++; it is never part
  of the Diskop library.
- Every new dependency is proposed in its own pull request with the audit
  below filled in.

## Hard requirements

A dependency is rejected if it:

- contains C or C++ code, links a native library, or needs a C toolchain;
- requires `bindgen`, `cmake`, `pkg-config`, or a system library;
- runs an external command-line tool;
- has a `build.rs` that does anything beyond trivial, auditable checks
  (build scripts are reviewed line by line);
- is unmaintained, yanked, or has known unpatched advisories;
- has a license outside the allowlist;
- pulls in `unsafe` code that has not been reviewed;
- targets only one platform without a cross-platform alternative.

## License allowlist

Allowed without further discussion:

- MIT
- Apache-2.0
- BSD-2-Clause
- BSD-3-Clause
- ISC
- Zlib
- Unicode-3.0 (and earlier Unicode data licenses)
- CC0-1.0 / public-domain dedications

Requires maintainer approval and a note in the pull request:

- MPL-2.0 (file-level copyleft)
- Apache-2.0 WITH LLVM-exception (only for tooling)

Not allowed:

- GPL-2.0, GPL-3.0, AGPL-3.0
- LGPL (any version)
- SSPL, BUSL, Commons Clause, or other non-open or non-commercial terms
- proprietary or unknown licenses

Dual-licensed crates are used under the most permissive compatible option.
License metadata is verified by `cargo-deny`, not just by the crates.io badge.

## Audit checklist

For each proposed dependency, document:

1. **Purpose** - why the crate is needed and what it replaces.
2. **Version and features** - exact version, enabled features, and whether
   default features are disabled.
3. **License** - of the crate and every transitive dependency.
4. **Native code** - confirm no C/C++/assembly, no native libraries, no
   `links` key.
5. **Build scripts** - read every `build.rs` in the tree.
6. **`unsafe` usage** - review or run `cargo geiger`; summarize.
7. **Maintenance** - recent releases, open security issues, ownership,
   download counts, and whether it is a single-maintainer project.
8. **Platforms** - Windows, Linux, and macOS support.
9. **Transitive tree** - `cargo tree -e normal` output or size summary.
10. **Alternative** - what a hand-written implementation would cost and
    whether the crate is worth it.

## Tooling

Planned checks:

```sh
cargo tree
cargo metadata --format-version 1
cargo deny check
cargo geiger
cargo audit
cargo machete   # unused dependencies
```

`cargo-deny` configuration (`deny.toml`) will encode the license allowlist,
banned crates, advisory checks, and source restrictions. CI gains a dependency
job once the first dependency exists.

## Feature policy

- Default features stay minimal.
- Optional format or codec support may be feature-gated if it pulls in a
  heavy dependency.
- Features are additive: enabling one must not disable another.
- No feature enables `unsafe` code in Diskop itself.

## Categories that will need decisions

When a format needs compression, checksums, GUIDs, or endian helpers, the
choice is made in the relevant roadmap phase and recorded here or in
[Technical Risks](Technical-Risks). Plausible categories include:

- DEFLATE implementation for QCOW2 and WIM (`miniz_oxide` is a pure-Rust
  candidate);
- XPRESS, LZX, and LZMS decoders for WIM/ESD - the hardest gap;
- zstd decoding for newer QCOW2 images;
- CRC32/CRC64 for GPT, VHD, VHDX, and WIM;
- error-derive macros (optional; hand-written errors remain the default);
- test-only property testing and fuzzing crates.

Being named here does not approve a crate.
