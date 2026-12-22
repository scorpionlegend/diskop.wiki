# Development Guidelines

This page summarizes how work happens in Diskop. The repository's
`CONTRIBUTING.md` is the authoritative file for contributors; this page adds
project-level workflow and planning conventions.

## Workflow

1. Pick an item from the [Roadmap](Roadmap) or open an issue describing a
   concrete problem.
2. Discuss design changes that affect architecture, the Pure Rust
   requirement, dependency policy, or long-term compatibility before writing
   code.
3. Create a focused branch from `main`.
4. Implement with tests and documentation.
5. Update the Wiki if the design or roadmap status changes.
6. Open a pull request and keep it green.
7. Squash-merge after review.

## Branch names

- `feat/<short-description>`
- `fix/<short-description>`
- `docs/<short-description>`
- `refactor/<short-description>`
- `test/<short-description>`
- `chore/<short-description>`

## Commit messages

Conventional Commits are used:

```text
<type>(<scope>): <summary>

<body explaining why>

<footer: refs, breaking changes>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `perf`.
Scopes match modules (`io`, `partition`, `containers::vhd`, `wiki`, ...).
Breaking changes use `!` and a `BREAKING CHANGE:` footer.

## Coding standards

- Idiomatic Rust, edition 2024, MSRV 1.85.
- No `unsafe` (`unsafe_code = "forbid"`).
- Public items are documented; modules have `//!` docs explaining purpose and
  boundaries.
- Errors are contextual; no panics for untrusted input.
- Checked arithmetic for anything derived from an image.
- No allocation sized from an untrusted field without a limit check.
- Keep modules independent: containers do not depend on each other.
- Avoid unnecessary abstractions and duplicated types; prefer clear, direct
  code.

## Formatting and lints

```sh
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features --all-targets
cargo test --doc --all-features
```

CI enforces all of the above on Windows, Linux, and macOS, plus the MSRV build
and rustdoc with warnings denied.

## Documentation

- Document *why*, not just *what*, for non-obvious parsing decisions.
- Record format quirks in the Wiki's [Supported Formats](Supported-Formats)
  page.
- Update [API Design](API-Design), [Architecture](Architecture), and
  [Roadmap](Roadmap) when behavior or plans change.
- Keep the [Changelog](Changelog) current for user-visible changes.

## Testing requirements

- New parsers need valid, malformed, and boundary tests.
- Bug fixes need a regression test.
- New dependencies need the audit described in the
  [Dependency Policy](Dependency-Policy).
- See [Testing Strategy](Testing-Strategy) for the full requirements.

## Pull requests

- One logical change per PR; smaller is better.
- Include motivation, design notes, and test evidence.
- Link the issue and the roadmap item.
- CI must be green.
- Update the roadmap checkboxes in the Wiki when a task is actually done.
- Do not include unrelated formatting or refactoring.
- Do not add generated files, build outputs, or large fixtures.

## Review checklist

- [ ] Bounds and overflow checks are present and tested.
- [ ] Allocations are limited.
- [ ] No panics on untrusted input.
- [ ] Errors are contextual.
- [ ] Public API is documented.
- [ ] Tests cover valid, malformed, and boundary cases.
- [ ] No new dependency without an audit.
- [ ] Docs, Wiki, roadmap, and changelog updated where needed.

## Releases

- Semantic versioning; pre-1.0 minor versions may break the API.
- Every release updates the [Changelog](Changelog) and is tagged in git.
- A release requires a green CI matrix, a dependency audit, and an updated
  roadmap.
- Publishing to crates.io happens only after the name and metadata are
  confirmed.
