# Bootloader Analysis

## OTA package examined

`update-kindle-almond-bt-PS7718_user_5826_0036609376900.bin`

Reported metadata:

- Device family: `almond`
- Fire OS: 7.7.1.8
- Android: 9 / SDK 28
- Build: `0036609376900`
- Build type: `release-keys`

## User-area bootloader partition

A read-only dump of the 4 MiB user-area `bootloader` partition was analyzed. Its payload after a 512-byte leading sector was 1,613,312 bytes and matched the OTA member `images/bootloader.bin.signed` by SHA-256.

See [Selected hashes](../evidence/hashes.md).

## Unsigned OTA bootloader member

The OTA also contains `images/bootloader.bin` (1,615,872 bytes). Static inspection reported:

- `@AML` marker at offset `0x10`
- BL2 region through approximately `0x14000`
- FIP magic at approximately `0x14010`
- FIP entries with UUIDs consistent with SCP/BL30, BL31, BL32, and BL33/U-Boot components

This is a structural description, not full validation of each component, signatures, or checksums.

The OTA updater reportedly selects `bootloader.bin` when `ro.boot.secure_cpu == "0"`, otherwise selecting `bootloader.bin.signed`. This updater branch does not establish every boot-time verification rule.

## Signed member

The signed member has high apparent entropy. Entropy alone cannot distinguish encryption, compression, signatures, or other binary formats. Do not call it encrypted without additional evidence.

## Boot image

The OTA `boot.img` was reported as 7,467,008 bytes. A previous local dump was reported to share that image's prefix. This does not establish whether a modified boot image is accepted by the device.

## Open boot-chain questions

- Which exact storage device and offsets does the F20 Boot ROM read on cold boot?
- Does the device use hardware boot partitions, the user-area bootloader partition, or a staged combination?
- What cryptographic checks are applied to each boot stage?
- Is AVB enabled, and which vbmeta/dm-verity configuration is authoritative?
- What does the reported kernel unlock state mean for image acceptance?

Generic Amlogic documentation and findings from other device models are hypotheses, not proof of the F20 boot path.
