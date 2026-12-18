# Secure-Boot Findings and Limitations

## Reported properties

The investigated device returned:

| Property | Reported value |
|---|---|
| `ro.boot.secure_cpu` | `1` |
| `ro.boot.unlocked_kernel` | `false` |
| `ro.boot.veritymode` | `eio` |
| `ro.boot.rpmb_state` | `1` |
| `ro.boot.arb_enabled` | `1` |
| `ro.boot.selinux` | `enforcing` |
| `ro.secure` | `1` |
| `ro.bootloader` | `unknown` |
| `ro.bootmode` | `unknown` |

Some reported partition verification properties were `0` for product, system, and vendor.

## Interpretation limits

- `ro.boot.secure_cpu=1` is consistent with a secure-CPU boot path, but does not by itself prove which image signatures are verified.
- `ro.boot.unlocked_kernel=false` is evidence against treating the kernel as unlocked, but it is not a complete bootloader status report.
- `ro.boot.veritymode=eio` describes a verity-related runtime mode; it does not alone prove AVB configuration or boot image signature policy.
- Root access and the ability to write a block device are separate from boot ROM or bootloader acceptance of modified images.
- The OTA updater's selection of a signed bootloader member is relevant evidence, but not a complete description of the boot chain.

## Current conclusion

There is insufficient verified evidence to claim that the F20 bootloader is unlocked, that dm-verity can be safely disabled, or that a Magisk-patched boot image will boot. Do not flash a modified image based on these observations.

## Additional evidence needed

- Inspect vbmeta and boot image headers/ramdisks from the exact firmware version.
- Identify the F20 boot chain using exact firmware/device evidence rather than generic Amlogic assumptions.
- Decode the ARM-mode code following the Thumb transition at `0x1c04`.
- Confirm read-only boot1 size and contents from the actual device.
- Establish a tested recovery path before any controlled write experiment.
