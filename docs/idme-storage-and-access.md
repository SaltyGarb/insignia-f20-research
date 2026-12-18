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
2. Open the supplied path write-only.
3. Seek to a supplied offset.
4. Write a supplied buffer.
5. Call `fsync`.
6. Close the file descriptor.
7. Call the helper with argument 0 on the normal cleanup path.

The caller/path analysis associates this writer with `/dev/block/mmcblk0boot1`; the helper itself accepts a path argument.

The helper at `0xa04` constructs a shell command that writes to `force_ro`. Its argument mapping is inverted relative to the sysfs value:

- Helper argument 1 writes `0` to `force_ro`.
- Helper argument 0 writes `1` to `force_ro`.

This toggles Linux software read-only protection. It does **not** unlock the bootloader or bypass secure boot.

### Writer error-path behavior

The disassembly from `0x18a0` through `0x1956` clarifies the cleanup behavior:

- On the normal path, the routine checks the `write` result, calls `fsync`, closes the descriptor, restores `force_ro`, and then compares the number of bytes written with the requested length.
- A complete write returns `0`; a nonnegative short write returns `1`.
- A write failure is logged, but control still proceeds through `fsync` and close before attempting to restore `force_ro`.
- An `fsync` failure is logged and then proceeds to close and restore `force_ro`.
- A close failure is logged and still proceeds to the restore helper.
- The visible open-failure and seek-failure branches return an error without reaching the restore helper. The seek-failure branch also appears not to close the opened descriptor.

The last point is a static control-flow finding: certain early failures may leave Linux software write protection disabled, and a seek failure may leave a descriptor open. It is not evidence that either failure occurred on the device. Do not execute this writer to test the behavior.

## Offset helper caveat

The helper around `0xaa0` reads `/sys/block/mmcblk0boot1/size`, subtracts `0x25800` sectors (153,600 sectors = 75 MiB), and multiplies the result by 512, clamping at zero if the size is smaller.

A 4 MiB boot1 partition would be 8,192 sectors, smaller than `0x25800`, so this calculation would clamp to zero. The significance is unresolved; verify the actual device's sysfs size and analyze the helper's callers before assuming where the blob begins.

## Safe inspection

Do not run IDME commands that set or clear values during research. Avoid `idme dump` because it can export device-specific identity data and credentials. Static analysis of the utility is preferred.

Never publish raw IDME blobs or sensitive IDME values.
