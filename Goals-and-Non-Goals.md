# Goals and Non-Goals

This page defines what Diskop is trying to become - and what it deliberately
is not. Scope changes should be reflected here and in the
[Roadmap](Roadmap).

## Goals

### Format support

- Read and inspect ISO 9660, UDF, WIM, ESD, VHD, VHDX, QCOW2, and RAW/IMG.
- Detect formats conservatively from documented signatures and structure.
- Expose a consistent image model across formats while rejecting unsupported
  features explicitly.
- Provide directory and file access for formats that define a file tree when
  it can be done safely.

### Correctness and safety

- Never modify a source image while reading or inspecting it.
- Never panic on malformed input; return contextual errors.
- Validate every offset, length, count, and structure before use.
- Handle integer overflow and out-of-bounds access explicitly.
- Bound memory, recursion, decompression, and backing-chain depth.
- Prefer streaming access for large images.

### Portability

- First-class support for Windows, Linux, and macOS.
- Isolate platform-specific code and avoid unnecessary OS dependencies.

### Maintainability

- Keep the public API independent of internal implementation dependencies.
- Avoid unnecessary abstractions and duplicated types.
- Use idiomatic Rust and documented, tested modules.
- Audit every dependency for license, native code, build scripts, and
  maintenance status.

### Reusability

- Remain independent of OpenInstall or any other product.
- Be embeddable by other Rust applications and libraries.

### Future capabilities (investigated, not promised)

- Image creation and modification for formats where Pure Rust
  implementations are feasible and safe.
- Bootable ISO mastering (El Torito, hybrid BIOS/UEFI) as a separate advanced
  capability - see [Bootable ISO Mastering](Bootable-ISO-Mastering).

## Non-Goals

- **Operating-system customization.** Unattended setup, driver injection,
  answer files, and installer workflows belong to applications built on top
  of Diskop.
- **User interfaces.** No GUI, TUI, or CLI product is part of the library.
- **Physical media writing.** Writing to physical disks or USB drives is out
  of scope. Diskop may write image *files* in the future; it is not a flashing
  tool.
- **General-purpose filesystem parsing.** Diskop is not NTFS, ext4, FAT, or
  APFS. Filesystem-specific operations belong to filesystem libraries.
  ISO 9660, UDF, and WIM are supported because they are the image containers
  themselves and their file-tree access is part of image access.
- **A QEMU, wimlib, or libarchive wrapper.** Diskop is a Pure Rust
  implementation, not a binding or a shell around external tools.
- **C or C++ dependencies.** No native libraries for library functionality.
- **External command-line utilities.** No `qemu-img`, `wimlib-imagex`,
  `mkisofs`, `xorriso`, or similar at runtime.
- **Installer or deployment logic.** No OpenInstall-specific naming, types,
  or dependencies.
- **Guaranteed write support.** Writing is evaluated per format and may be
  rejected if it cannot be implemented correctly and safely.

## Deferred versus excluded

Some capabilities are **deferred** rather than excluded: writing image files,
bootable-media mastering, and WIM modification may be revisited after the
read paths are stable. Others are **excluded** by design: OS customization,
UIs, physical-media flashing, and product-specific logic.

Any proposal that changes these boundaries should be discussed in an issue
before implementation.
