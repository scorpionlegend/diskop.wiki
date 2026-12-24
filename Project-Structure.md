# Project Structure

Diskop is a single Rust library crate. The layout is intentionally modular:
each top-level module owns one concern and can grow into a directory without
changing the public paths.

## Current layout

As of the initial project setup:

```text
diskop/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   ├── config.yml
│   │   └── feature_request.yml
│   ├── pull_request_template.md
│   └── workflows/
│       └── ci.yml
├── fuzz/
│   ├── .gitignore
│   ├── Cargo.lock
│   ├── Cargo.toml
│   ├── README.md
│   └── fuzz_targets/
│       └── detect_raw.rs
├── src/
│   ├── block.rs
│   ├── containers/
│   │   ├── mod.rs
│   │   └── raw.rs
│   ├── detect.rs
│   ├── error.rs
│   ├── image.rs
│   ├── io/
│   │   ├── mod.rs
│   │   ├── adapters.rs
│   │   ├── file.rs
│   │   ├── memory.rs
│   │   └── read_at.rs
│   ├── lib.rs
│   ├── limits.rs
│   ├── partition/
│   │   ├── mod.rs
│   │   ├── ebr.rs
│   │   ├── gpt.rs
│   │   └── mbr.rs
│   └── volume.rs
├── testdata/
│   └── README.md
├── tests/
│   ├── common/
│   │   └── mod.rs
│   ├── fixtures.rs
│   ├── malformed.rs
│   └── partition_tables.rs
├── .gitignore
├── Cargo.toml
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

The crate builds as an empty, documented skeleton. No format parsers exist
yet.

## Planned growth

Modules split into directories as they gain implementation. The intended
shape after the read-path phases:

```text
src/
├── lib.rs
├── error.rs
├── limits.rs
├── io/
│   ├── mod.rs
│   ├── read_at.rs        # ReadAt trait, helpers, exact reads
│   ├── file.rs           # file-backed source
│   ├── memory.rs         # memory-backed source
│   └── adapters.rs       # sub-range, buffered, limited views
├── detect.rs
├── image.rs
├── block.rs
├── partition/
│   ├── mod.rs
│   ├── mbr.rs
│   ├── ebr.rs
│   └── gpt.rs
├── volume.rs
└── containers/
    ├── mod.rs
    ├── raw.rs
    ├── iso.rs
    ├── udf.rs
    ├── wim.rs
    ├── esd.rs
    ├── vhd.rs
    ├── vhdx.rs
    └── qcow2.rs
```

Additional directories appear only when they have real content:

```text
tests/          integration tests
testdata/       small, license-compatible fixtures (large files gitignored)
fuzz/           cargo-fuzz targets and corpora
benches/        performance and memory benchmarks
```

## Ownership rules

- `io` knows nothing about image formats.
- `detect` may probe signatures but must not become a parser.
- `image` defines shared vocabulary, not format-specific types.
- `partition` and `volume` are independent of container formats.
- `containers/*` may use the shared layers but never each other.
- `error` and `limits` are leaf modules used everywhere.
- Platform-specific code lives only in `io` (and future platform shims).

## Naming

- Public types use descriptive names (`PartitionTable`, `ImageMetadata`).
- Format modules are named after the format (`iso`, `udf`, `wim`, `vhdx`).
- Avoid abbreviations unless they are the format's standard name (MBR, GPT,
  LBA, WIM, VHD).
- Repetition across modules is acceptable when it keeps the public API clear;
  Clippy's `module_name_repetitions` is allowed for that reason.

## Repository versus Wiki

The repository contains code, build configuration, CI, and contributor
guidance. Design documents, format notes, and the roadmap live in this Wiki,
which belongs to the same repository. The two are updated together: a change
that affects design or roadmap status should update both the code and the
relevant Wiki page.
