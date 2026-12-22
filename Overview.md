# Overview

Diskop is a reusable, cross-platform Rust library for working with disk
images: identifying their format, inspecting their metadata, reading their
contents, discovering partitions and volumes, and - eventually - creating
images.

It is a library, not an application. It has no user interface, no installer
logic, and no operating-system customization features. Rust applications
embed Diskop to do the image-level work and build their own product-specific
behavior on top.

## The problem

Disk-image handling is usually spread across C libraries, external
command-line tools, and platform-specific code. That makes it hard to build
portable, memory-safe tooling, and it makes malformed images a security
concern. Diskop aims to provide one audited, Pure Rust implementation with a
consistent API and explicit handling of untrusted input.

## What Diskop does

At the image level, Diskop is responsible for:

- **Detection** - recognizing ISO 9660, UDF, WIM, ESD, VHD, VHDX, QCOW2, and
  RAW/IMG images from documented signatures and structural probes.
- **Inspection** - exposing format metadata such as virtual size, sector
  size, image indexes, compression, and partition layout.
- **Reading** - providing random-access, streaming byte access without
  loading whole images into memory.
- **Block access** - presenting images and partitions as virtual block
  devices.
- **Partition discovery** - parsing MBR (with extended partitions) and GPT.
- **Volume enumeration** - describing the regions that filesystems can be
  mounted from.
- **Container file access** - directory and file traversal where the format
  itself defines a file tree (ISO 9660, UDF, WIM).
- **Future creation and writing** - investigated per format, never promised
  unless it can be done correctly and safely in Pure Rust.

## Who it is for

- Rust applications that install, deploy, inspect, or convert operating
  systems and need to read vendor images.
- Tooling for embedded systems, virtual machines, and backup/recovery.
- Test and forensics utilities that need a safe, bounded parser.
- Other libraries that want a reusable image abstraction instead of
  reimplementing format parsing.

## Design posture

Diskop treats every image as hostile input. It forbids `unsafe`, bounds all
allocations and recursion, validates every offset and length, and returns
contextual errors instead of panicking or guessing. Reading never modifies the
source image.

The library is Pure Rust: no C or C++ libraries and no external command-line
utilities are used for library functionality. Dependencies are audited under
the [Dependency Policy](Dependency-Policy).

## Scope at a glance

```text
Diskop
├── image containers   RAW, ISO, UDF, WIM, ESD, VHD, VHDX, QCOW2
├── byte access        random-access + streaming sources
├── virtual blocks     image-backed and partition-backed devices
├── partitioning       MBR / EBR / GPT
├── volumes            enumeration and extent description
└── metadata           detection, inspection, errors, limits
```

Filesystem-specific operations belong to filesystem libraries where
appropriate. Operating-system customization belongs to applications built on
top of Diskop. See [Goals and Non-Goals](Goals-and-Non-Goals) and
[Architecture](Architecture) for the boundaries in detail.

## Status

Early development. See the [Roadmap](Roadmap) for the phased plan and
[Changelog](Changelog) for what has actually landed.
