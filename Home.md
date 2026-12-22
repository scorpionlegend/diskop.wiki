# Diskop Wiki

**Diskop** is a Pure Rust library for disk-image detection, inspection,
reading, partition discovery, and image creation.

This Wiki is the project's central technical documentation and development
planning location. The repository is at
<https://github.com/scorpionlegend/diskop>.

## Quick facts

| | |
| --- | --- |
| Language | Rust (edition 2024, MSRV 1.85) |
| Crate | `diskop` |
| Kind | Library crate |
| License | MIT |
| Platforms | Windows, Linux, macOS |
| Status | Early development - foundation only, no formats implemented |

## Documentation index

- [Overview](Overview) - what Diskop is and who it is for
- [Goals and Non-Goals](Goals-and-Non-Goals) - scope boundaries
- [Architecture](Architecture) - layers, abstractions, and data flow
- [Project Structure](Project-Structure) - repository and module layout
- [Supported Formats](Supported-Formats) - format matrix and per-format notes
- [API Design](API-Design) - proposed public interfaces and principles
- [Dependency Policy](Dependency-Policy) - what dependencies are acceptable
- [Safety and Security](Safety-and-Security) - untrusted-input threat model
- [Testing Strategy](Testing-Strategy) - fixtures, malformed inputs, fuzzing
- [Development Guidelines](Development-Guidelines) - workflow and conventions
- [Roadmap](Roadmap) - phased plan with tracked tasks
- [Technical Risks](Technical-Risks) - known risks and mitigations
- [Bootable ISO Mastering](Bootable-ISO-Mastering) - advanced future capability
- [Changelog](Changelog) - notable project changes

## Where to start

- **Using Diskop:** read [Overview](Overview), then
  [Supported Formats](Supported-Formats).
- **Contributing:** read [Development Guidelines](Development-Guidelines),
  [Testing Strategy](Testing-Strategy), and the repository's
  `CONTRIBUTING.md`.
- **Planning:** read [Roadmap](Roadmap) and [Technical Risks](Technical-Risks).

## Status

The project structure, CI, contribution guidelines, and roadmap are
established. No image-format parsers are implemented yet. Development follows
the phases in the [Roadmap](Roadmap).
