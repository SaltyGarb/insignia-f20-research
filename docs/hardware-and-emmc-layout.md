# Hardware and eMMC Layout

## Device identification

Reported device and device-tree information:

| Property | Value |
|---|---|
| Product | Insignia F20 Fire TV |
| SoC/platform family | Amlogic T5D / T950D4 AM301 1.5G |
| Device-tree compatible | `amlogic,t5d_t950d4_ad82120b-hw-am301-1.5g` |
| `ro.board.platform` | `almond` |
| `ro.hardware` | `amlogic` |
| CPU architecture | ARMv7, `armv7l` / `armeabi-v7a` |
| Kernel | 4.9.113 |
| eMMC name | `8GTF4R` |

These values describe one investigated device and should be confirmed on other F20 units.

## eMMC capacity

The user-area block size was reported as 15,269,888 sectors of 512 bytes:

- 7,818,182,656 bytes
- 7,456 MiB
- approximately 7.28 GiB

Linux exposed:

| Device | Capacity |
|---|---:|
| `mmcblk0` (user area) | 7,456 MiB |
| `mmcblk0boot0` | 4 MiB |
| `mmcblk0boot1` | 4 MiB |
| `mmcblk0rpmb` | 512 KiB |

Reported EXT_CSD values:

| Field | Value | Notes |
|---|---:|---|
| BOOT_BUS_WIDTH (177) | `0x02` | Boot bus configuration field |
| BOOT_CONFIG_PROT (178) | `0x00` | Boot configuration protection field |
| PARTITION_CONFIG (179) | `0x00` | eMMC boot partition selection disabled in this field |
| BOOT_SIZE_MULT (226) | `0x20` | 4 MiB per hardware boot partition |

The `PARTITION_CONFIG` value alone does not prove whether the SoC Boot ROM can access boot0 or boot1 through another mechanism.

## User-area partition table

The observed user-area partitioning is MBR with an extended partition containing logical partitions.

| Partition | Number | Start sector | Size (sectors) | Size |
|---|---:|---:|---:|---:|
| bootloader | 1 | 0 | 8,192 | 4 MiB |
| reserved | 2 | 73,728 | 16,384 | 8 MiB |
| tee | 3 | 106,496 | 65,536 | 32 MiB |
| logo | 4 | 188,416 | 16,384 | 8 MiB |
| recovery | 5 | 221,184 | 49,152 | 24 MiB |
| misc | 6 | 286,720 | 16,384 | 8 MiB |
| dtbo | 7 | 319,488 | 16,384 | 8 MiB |
| cri_data | 8 | 352,256 | 16,384 | 8 MiB |
| boot | 9 | 385,024 | 32,768 | 16 MiB |
| vendor | 10 | 434,176 | 655,360 | 320 MiB |
| odm | 11 | 1,105,920 | 262,144 | 128 MiB |
| system | 12 | 1,384,448 | 3,891,200 | 1,900 MiB |
| product | 13 | 5,292,032 | 262,144 | 128 MiB |
| tvconfig | 14 | 5,570,560 | 327,680 | 160 MiB |
| cache | 15 | 5,914,624 | 1,048,576 | 512 MiB |
| bak | 16 | 6,979,584 | 16,384 | 8 MiB |
| data | 17 | 7,012,352 | 8,257,536 | 4,032 MiB |

Do not rewrite or convert the partition table based on a tool's suggested GPT interpretation. Current evidence indicates MBR.

## Backup record

A full user-area image was created by a read-only `dd` operation and copied to a workstation. Its SHA-256 is listed in [Selected hashes](../evidence/hashes.md). The image itself is intentionally excluded from this repository.
