# Selected Hashes

These hashes identify artifacts examined during the investigation. The corresponding binary images are not included in this repository.

| Artifact | Size | SHA-256 |
|---|---:|---|
| User-area `bootloader` partition dump (full partition) | 4,194,304 bytes | `1c940541626fb361cae4df78bc720af01d9dbd9e86ee9bbb7e69aeca2a2edd83` |
| Extracted user-area bootloader payload | 1,613,312 bytes | `20abeebc1fe4612012b7e249b1df9ad25a44a9960a46b8f210d68c844b3c7066` |
| OTA `images/bootloader.bin.signed` | 1,613,312 bytes | `20abeebc1fe4612012b7e249b1df9ad25a44a9960a46b8f210d68c844b3c7066` |
| OTA `images/bootloader.bin` (unsigned member) | 1,615,872 bytes | `477396fab6e261727b3ab7df10cc590689e4989499a86746c980f63fb520da99` |
| Full user-area eMMC image | 7,818,182,656 bytes | `f29d1a41842a85c3e22d5344d20c6b351c916486182eb65896a9e0ef18f537ac` |

Firmware package examined: `update-kindle-almond-bt-PS7718_user_5826_0036609376900.bin`.

**Privacy note:** Hashes are generally safer to publish than device images, but verify that accompanying metadata does not expose device-specific credentials or identifiers.
