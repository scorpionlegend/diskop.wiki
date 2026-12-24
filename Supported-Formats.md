# Supported Formats

Diskop aims to support the following image formats. Support is added
incrementally; this page is the authoritative status matrix. Checkboxes and
phase references are mirrored in the [Roadmap](Roadmap).

## Status matrix

| Format | Container kind | Block access | File access | Writing | Status |
| --- | --- | --- | --- | --- | --- |
| RAW / IMG | Unstructured byte stream | Yes | No (filesystem-dependent) | Future, simple | Implemented (Phase 1) |
| VHD | Virtual disk | Yes | No | Investigate | Planned (Phase 3) |
| VHDX | Virtual disk | Yes | No | Investigate | Planned (Phase 3) |
| QCOW2 | Virtual disk | Yes | No | Investigate | Planned (Phase 4) |
| ISO 9660 | Optical filesystem image | Yes | Yes | Investigate | Planned (Phase 5) |
| UDF | Optical filesystem image | Yes | Yes | Investigate | Planned (Phase 5) |
| WIM | Archive / imaging format | No | Yes | Investigate | Planned (Phase 6) |
| ESD | Solid-compressed WIM | No | Yes (if codec available) | No | Investigational (Phase 6) |

"Block access" means the format exposes a flat logical block device.
"File access" means the format defines a directory and file tree that Diskop
can traverse. A format may provide both, one, or neither.

## Format notes

### RAW / IMG

A byte-for-byte image with no container metadata. Any structure (MBR, GPT,
filesystem) is discovered by the layers above. RAW has no magic number, so
detection is a fallback: it is chosen only when the caller asks for it or when
no structured format matches and the content is plausibly a disk. RAW is the
first format implemented because it exercises the `ReadAt` and block-device
core without format-specific parsing.

Implemented as `RawImage`: byte access through `ReadAt`, metadata through
`Image`, and block access through `BlockDevice` with a configurable block
size (512 bytes by default; use 2048 for optical images or 4096 for 4 KB
disks). Trailing bytes shorter than one block remain readable as bytes but are
not addressable as blocks.

### VHD (Virtual Hard Disk)

Fixed VHD reading is implemented in `VhdImage`; dynamic and differencing VHD
reading remain planned.

The legacy Microsoft virtual disk format. Variants include fixed, dynamic,
and differencing disks. Important details:

- a 512-byte footer with a `conectix` cookie and checksum;
- a dynamic header (`cxsparse`) and block allocation table;
- sector bitmaps for allocated blocks;
- parent locators for differencing disks;
- 512-byte logical sectors and a virtual-size limit around 2 TiB.

Differencing chains require a caller-provided backing resolver. Malformed
footers, bad checksums, and out-of-range BAT entries must be rejected.

### VHDX (Virtual Hard Disk v2)

The modern Microsoft format, with a 1 MB-aligned structure:

- file identifier `vhdxfile`;
- two headers with checksums and sequence numbers;
- a region table pointing at metadata and the block allocation table;
- metadata items including virtual size, logical and physical sector size,
  and parent locators;
- a log region that may require replay on dirty images;
- support for 512-byte and 4 KB logical sectors.

Log replay is a correctness and safety question: Diskop must either replay
safely in read-only mode or reject dirty images with a clear error. Differencing
chains again use a caller-provided resolver.

### QCOW2 (QEMU copy-on-write v2)

A cluster-based sparse format. Versions 2 and 3 are targeted. Important
details:

- magic `QFI\xfb` and a versioned header;
- L1/L2 tables, refcount tables, snapshots;
- backing file references;
- optional compression (zlib, and in v3 other types such as zstd);
- extended L2 entries, subclusters, external data files, and dirty bitmaps in
  newer versions;
- encryption (legacy AES and LUKS) - planned to be **rejected** initially.

Not every QCOW2 feature needs support, but every unsupported feature must be
detected and reported explicitly.

### ISO 9660

The classic optical filesystem. Core structures:

- 2048-byte logical sectors;
- volume descriptors starting at sector 16, with `CD001` identifiers;
- primary volume descriptor, supplementary descriptors (Joliet), boot
  records (El Torito), and a terminator;
- path tables and directory records;
- Rock Ridge extensions through SUSP system-use areas;
- multi-extent files, interleaving, and ISO 9660:1999 variants.

Reading directories and files is in scope. Boot catalog *reading* may be
exposed as metadata; bootable-media *creation* is a separate advanced
capability (see [Bootable ISO Mastering](Bootable-ISO-Mastering)).

### UDF (Universal Disk Format)

The ECMA-167-based optical filesystem used by many ISOs and DVD/Blu-ray
images. Important details:

- volume recognition sequence at sector 16 (`BEA01`, `NSR02`/`NSR03`,
  `TEA01`);
- anchor volume descriptor pointers at sector 256 and at/near the end;
- main and reserve volume descriptor sequences;
- logical volume and partition descriptors;
- file set descriptors, file entries, and allocation descriptors;
- directory and file access;
- revisions commonly seen: 1.02, 2.01, 2.60;
- VAT, sparing tables, metadata partitions, and pseudo-overwrite semantics in
  some media types.

UDF is large and variant-heavy. A bounded, well-tested read-only subset is the
goal; exotic write-oriented features may be rejected explicitly.

### WIM (Windows Imaging Format)

An archive for capturing filesystem images, usually with multiple indexes.
Important details:

- 208-byte header with `MSWIM\0\0\0` magic, flags, compression chunk size,
  part numbers, image count, and resource offsets;
- resource table and XML metadata;
- per-image metadata and directory entries with UTF-16 names;
- compression: XPRESS, LZX, and LZMS depending on the image;
- solid resources, split WIM parts, integrity tables, and boot metadata.

Diskop targets read-only metadata, image indexes, and file extraction.
Compression codec support is a major dependency decision (see
[Technical Risks](Technical-Risks)).

### ESD

ESD is not a distinct container format: it is a WIM variant, typically using
solid LZMS compression. Some vendor ESD files may also be encrypted. Diskop
will classify these as the WIM family, expose what it can, and explicitly
reject encrypted or unsupported variants. ESD support is investigational and
must not be advertised until it works.

## Detection and ambiguity

Detection uses documented signatures, but some images legitimately match more
than one format:

- **Hybrid ISO/UDF** images contain both ISO 9660 and UDF structures.
- **WIM/ESD** share the same magic and differ by compression metadata.
- **RAW** can contain any other format's bytes at an offset.

The API must therefore allow a caller to select an explicit format or layer
instead of forcing a single lossy answer. Detection returns
`Detection::Ambiguous` for such images and the caller selects the layer; see
[API Design](API-Design).
