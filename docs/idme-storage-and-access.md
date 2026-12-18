# IDME Storage and Access

## Observed utility paths

The analyzed `idme_f20` binary contains references to:

- `/sys/block/mmcblk0boot1/force_ro`
- `/sys/block/mmcblk0boot1/size`
- `/dev/block/mmcblk0boot1`

This is strong evidence that the utility targets eMMC hardware boot partition 1 for IDME-related operations.

## Configuration initializer and target region

The initializer at `0xd14` populates a global configuration structure. Its first three words are:

| Structure offset | Value/meaning | Evidence |
|---|---|---|
| `+0` | Calculated byte offset | Return value from helper `0xaa0` |
| `+4` | Pointer to `/dev/block/mmcblk0boot1` | PC-relative string address |
| `+8` | `153600` bytes (`0x25800`, 150 KiB) | Immediate loaded into `r7` |

The initializer stores these words with `stmia.w r4, {r0, r1, r7}` at `0xd42`.

It also initializes words at offsets `+12` through `+32`. The word at `+32` is later loaded and used as a function pointer by the wrapper at `0xfb8`. Resolving the PC-relative literal loaded into `r6` at `0xd36` and added to `pc` at `0xd40` gives the Thumb function pointer `0x0ed9` (code address `0x0ed8`). The callback's behavior and contract remain to be documented.

### Offset calculation at 0xaa0

The helper reads `/sys/block/mmcblk0boot1/size`, parses the sector count, then calculates:

```c
offset_bytes = (sector_count * 512) - 0x25800;
if (offset_bytes <= 0)
    offset_bytes = 0;
```

Important unit distinction: `0x25800` is subtracted **after** the sector count is shifted left by 9 (multiplied by 512). It is therefore **153,600 bytes (150 KiB)**, not 153,600 sectors.

The configured range is consequently:

- Device: `/dev/block/mmcblk0boot1`
- Length: 153,600 bytes
- Offset: partition size in bytes minus 153,600, clamped to zero

This describes the configuration passed to the relevant helpers. It does not establish that the region is a boot image or that it can hold an arbitrary image. The actual `mmcblk0boot1` size on the device must be established independently before calculating a concrete offset.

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

## Wrapper and operation dispatch

The wrapper beginning at `0xfb8`:

1. Saves its two incoming arguments.
2. Calls the configuration initializer at `0xd14`.
3. Loads the function pointer stored at global configuration offset `+32`.
4. If that pointer is nonzero, calls it with the original two arguments.
5. If it is zero, calls the fallback handler at `0x1028` with those arguments.

The call at `0xfd0` is an indirect `blx r2`, where `r2` was loaded from configuration offset `+32`. The initializer's literal arithmetic resolves this pointer to `0x0ed9` (Thumb code begins at `0x0ed8`). Therefore, the callback path is populated in this analyzed build; the fallback at `0x1028` is taken only if the field is zero at runtime. The callback's semantics still need to be confirmed by disassembling `0x0ed8` through the wrapper at `0x0fb8`.

The fallback handler at `0x1028` begins by examining its first argument (with bit 0 cleared) and comparing it with 2. It accesses strings through the second argument, allocates a buffer using the configured length at structure offset `+8`, and calls the reader at `0x1760` on one path. Its remaining branches and relationship to the higher-level commands require further analysis. Do not assume this fallback is the normal path when the callback pointer is nonzero.

## Safe inspection

Do not run IDME commands that set or clear values during research. Avoid `idme dump` because it can export device-specific identity data and credentials. Static analysis of the utility is preferred.

Never publish raw IDME blobs or sensitive IDME values.
