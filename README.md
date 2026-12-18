# Insignia F20 / Fire TV Research

Independent hardware research and reverse engineering notes for the Insignia F20 Amazon Fire TV platform.

> **Status:** Work in progress. This repository records observations from one rooted F20 device and analysis of its firmware/utility binaries. It is not a verified firmware modification guide.

## Scope

- Hardware identification and eMMC layout
- Boot-chain and bootloader image structure
- IDME storage and binary format
- Secure-boot observations and unanswered questions
- Recovery-safe research practices

## Current findings

- Device reports an Amlogic T5D / T950D4 AM301 1.5G platform, with `ro.board.platform=almond` and `ro.hardware=amlogic`.
- The device uses eMMC with a user area plus hardware boot0, boot1, and RPMB devices exposed by Linux.
- The user-area partition table is an MBR with an extended partition containing logical partitions.
- The 4 MiB user-area `bootloader` partition payload matches the `images/bootloader.bin.signed` member of the examined OTA package by SHA-256.
- The IDME utility contains references to `/dev/block/mmcblk0boot1` and `/sys/block/mmcblk0boot1/force_ro`, and its write routine temporarily clears Linux's force-read-only flag before writing to boot1.
- Static analysis of the IDME parser supports a sequential record format: a 16-byte blob header, a 28-byte per-record header, a value length at record offset +16, a value at +28, and four-byte alignment of value storage.

## Documentation

- [Hardware and eMMC layout](docs/hardware-and-emmc-layout.md)
- [Bootloader analysis](docs/bootloader-analysis.md)
- [IDME binary format](docs/idme-format.md)
- [IDME storage and access](docs/idme-storage-and-access.md)
- [Secure-boot findings](docs/secure-boot-findings.md)
- [Research methodology and safety](docs/research-methodology.md)
- [Selected hashes](evidence/hashes.md)

## Evidence labels

- **Observed:** Directly reported by the device, a command output, or binary inspection.
- **Strongly supported:** Multiple observations support the interpretation, but a key part remains unverified.
- **Hypothesis:** A plausible interpretation that needs further testing.
- **Unknown:** Not established by current evidence.

## Safety and privacy

Do not publish raw IDME blobs, full eMMC images, partition dumps, serial numbers, MAC addresses, unlock codes, certificates, or other per-device identifiers. IDME data can contain device-specific credentials and identity data.

No write/flash procedure is provided here. Root access and the ability to toggle Linux `force_ro` do **not** establish that modified boot images will pass device boot verification. Do not write to eMMC, boot partitions, or IDME based solely on these notes.

## Disclaimer

This is independent community research. Amazon, Insignia, and Amlogic are not affiliated with this repository. Names and trademarks belong to their respective owners.
