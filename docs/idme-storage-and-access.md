# IDME Storage and Access

## Observed utility paths

The analyzed `idme_f20` binary contains references to:

- `/sys/block/mmcblk0boot1/force_ro`
- `/sys/block/mmcblk0boot1/size`
- `/dev/block/mmcblk0boot1`

This is strong evidence that the utility targets eMMC hardware boot partition 1 for IDME-related operations.

## Read-only file helper

The generic reader inspected around `0x1760`:

1. Opens a supplied path read-only.
2. Seeks to a supplied offset.
3. Clears the destination buffer.
4. Reads the requested length.
5. Checks that the exact expected number of bytes was read.
6. Calls a validator after a complete read.

This function alone does not identify its caller's path or prove the exact location of the IDME blob.

## Write helper

The routine identified around `0x1868` appears to:

1. Call the writable helper with argument 1.
2. Open `/dev/block/mmcblk0boot1` write-only.
3. Seek to a supplied offset.
4. Write a supplied buffer.
5. Call `fsync` and close.
6. Call the helper with argument 0.

The helper at `0xa04` constructs a shell command that writes to `force_ro`. Its argument mapping is inverted relative to the sysfs value:

- Helper argument 1 writes `0` to `force_ro`.
- Helper argument 0 writes `1` to `force_ro`.

This toggles Linux software read-only protection. It does **not** unlock the bootloader or bypass secure boot.

## Offset helper caveat

The helper around `0xaa0` reads `/sys/block/mmcblk0boot1/size`, subtracts `0x25800` sectors (153,600 sectors = 75 MiB), and multiplies the result by 512, clamping at zero if the size is smaller.

A 4 MiB boot1 partition would be 8,192 sectors, smaller than `0x25800`, so this calculation would clamp to zero. The significance is unresolved; verify the actual device's sysfs size and analyze the helper's callers before assuming where the blob begins.

## Safe inspection

Do not run IDME commands that set or clear values during research. Avoid `idme dump` because it can export device-specific identity data and credentials. Static analysis of the utility is preferred.

Never publish raw IDME blobs or sensitive IDME values.
