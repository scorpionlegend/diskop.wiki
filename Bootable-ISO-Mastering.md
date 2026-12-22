# Bootable ISO Mastering

This page documents bootable ISO mastering as a **separate advanced
capability**, distinct from ordinary ISO 9660/UDF authoring. It is not part of
the initial roadmap commitments and will only be attempted after basic ISO
authoring exists and is well tested.

## What "bootable" means

A bootable optical image contains boot code plus a specification of how
firmware should load it:

- **El Torito** boot catalog in the ISO 9660 system area, describing one or
  more boot entries.
- **BIOS boot images** - typically a no-emulation image such as an El Torito
  entry pointing at an isolinux/grub image, or floppy/hard-disk emulation for
  legacy systems.
- **UEFI boot images** - usually a small FAT filesystem image containing
  `EFI/BOOT/BOOTX64.EFI` (and friends), referenced from a second El Torito
  entry.
- **Hybrid MBR/GPT** - optional partitioning metadata that lets the same file
  boot from USB media, not just optical drives.

## Components

### El Torito boot catalog

- Validation entry with platform ID, checksum, and a 56-byte identifier.
- Initial/default entry: boot indicator, media type (no emulation, 1.2/1.44/
  2.88 MB floppy, hard disk), load segment, sector count, load address.
- Additional section entries for UEFI and other platforms.
- Language and section headers for multi-entry catalogs.

### Boot images

- BIOS images are typically small binary blobs (for example ISOLINUX or Grub)
  with a known load contract.
- UEFI images are FAT12/FAT16 images (often a few MiB) containing boot
  executables and drivers.
- Each image must be aligned and sized correctly, and its sector count must
  fit the catalog entry.

### Hybrid media

- An MBR with a partition entry covering the ISO, often with a protective GPT
  and a backup GPT at the end.
- The ISO must be laid out so that both optical and USB boot paths work.
- The 32 KiB "system area" at the start of the ISO is shared between the
  partition table and the El Torito structures, which creates layout
  constraints.

## Why it is separate from ISO authoring

Basic ISO authoring produces a valid filesystem. Bootable mastering adds
firmware contracts, binary boot images, checksums, alignment rules, hybrid
partition tables, and a large validation matrix (BIOS, UEFI, optical, USB,
virtual machines, and real hardware). It is a distinct project-sized feature
with its own design document.

## Preconditions

- [ ] ISO 9660 authoring works and is validated.
- [ ] El Torito boot catalog *reading* exists (Phase 5).
- [ ] UDF bridge support is understood if required by the boot images.
- [ ] A test environment with QEMU/OVM and firmware variants is available.
- [ ] Boot image sources are license-compatible.

## Proposed milestones

- [ ] Document the exact El Torito and hybrid layouts.
- [ ] Add boot catalog writing to the ISO writer.
- [ ] Support a single no-emulation BIOS boot entry.
- [ ] Support a UEFI FAT boot entry.
- [ ] Support combined BIOS+UEFI images.
- [ ] Add hybrid MBR/GPT generation.
- [ ] Validate in QEMU (BIOS and UEFI), VirtualBox/VMware if available, and on
      real hardware where possible.
- [ ] Document limitations.

## Testing

- Boot in QEMU with SeaBIOS and with UEFI firmware.
- Verify the catalog checksums and entries with an independent reader.
- Verify the ISO still mounts as a normal filesystem.
- Verify hybrid USB images boot in both modes.
- Treat real-hardware testing as best-effort, not a CI requirement.

## Risks

- Boot images are opaque binaries; misconfiguration can brick a test VM but
  not hardware.
- Firmware quirks are common.
- Hybrid layouts interact with the ISO's system area.
- UEFI FAT images add a filesystem writer dependency.
- Validation is slow and environment-dependent.

## Non-goals

- Building boot images from source.
- Signing bootloaders.
- Secure Boot key management.
- Supporting every firmware or every platform.
- Replacing dedicated tools such as xorriso; Diskop aims to be a library for
  its own supported subset.
