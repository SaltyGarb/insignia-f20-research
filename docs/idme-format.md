# IDME Blob Format (Static Analysis)

## Status

This format description is based on static analysis of the F20 `idme` utility and previously observed local hexdumps. It is a working interpretation, not a published vendor specification.

## Blob header

| Offset | Size | Interpretation |
|---|---:|---|
| `0x00` | 8 bytes | Magic observed as `beefdeed` |
| `0x08` | 4 bytes | Version observed as `2.1` |
| `0x0C` | 4 bytes | Record count; iterator initialization loads this word |

Iterator initialization at `0x1980` sets the current record pointer to `blob + 16`, reads the count from `blob + 12`, and initializes index/state fields.

## Record layout

| Relative offset | Size | Interpretation | Confidence |
|---|---:|---|---|
| `+0` | 16 bytes | Name field | Strongly supported by record layout and lookup path; compared using `strcmp()` semantics (see below) |
| `+16` | 4 bytes | Value length | Confirmed by parser loads at `0x19f8` and accessor at `0x1ae8` |
| `+20` | 4 bytes | Metadata field; meaning unknown | Unknown |
| `+24` | 4 bytes | Metadata field; meaning unknown | Unknown |
| `+28` | Variable | Value bytes | Confirmed by accessor at `0x1abc` |

Next record calculation:

`next = current + 28 + ((value_length + 3) & ~3)`

This aligns value storage to a four-byte boundary.

## Parser routines inspected

- **Iterator init — 0x1980:** Initializes an iterator-like structure with blob base at +0, current record pointer at +4 (set to blob +16), count at +8 (loaded from blob +12), and index/state fields at +12 and +16 initialized to 1.
- **Advance — 0x19f8:** Loads value length from record offset +16, aligns it to four bytes, and advances by the 28-byte record header plus aligned value size.
- **Value pointer — 0x1abc:** Returns current record pointer +28.
- **Value length — 0x1ae8:** Returns the 32-bit value length from record offset +16.
- **Name lookup wrapper — 0x1a8c:** Checks that both arguments are non-null, loads the current record pointer from the iterator structure, then branches through a Thumb-to-ARM trampoline to `strcmp@plt` at `0x0934`.
- **Sequential lookup — 0x1b14:** Iterates through records, compares a supplied name, advances the iterator, and returns the matching value pointer.

This is sequential traversal of contiguous records, **not a linked list**.

## Name comparison

The lookup comparison is now identified:

- At `0x1a8c`, the function checks that the iterator/context pointer and requested-name pointer are non-null.
- It loads the current record pointer from `[iterator + 4]` into `r0`; the requested name remains in `r1`.
- It branches to `0x1c04`, which begins with `bx pc` at `0x1c04` and a NOP at `0x1c06` to switch from Thumb to ARM state.
- The ARM trampoline at `0x1c08` branches to `0x0934`, identified by the ELF PLT as `strcmp@plt`.

Therefore, the record name is compared with the requested name using standard `strcmp()` semantics: byte-wise comparison of NUL-terminated strings, stopping at the first differing byte or NUL terminator. This is not a fixed-width 16-byte binary comparison.

**Bounds/termination caveat:** The inspected lookup path does not show a length-bounded comparison or an explicit check that the record name contains a NUL byte within its 16-byte name field. Do not assume such validation is absent from the entire parser; the record validator and blob validation path have not yet been fully analyzed. If a malformed record lacks an in-field terminator, `strcmp()` could read beyond the nominal name field.

## Unknown metadata

A previously observed record had words `0x00000001` and `0x00000124` at the two metadata positions. Their meanings are not established. In particular, `0x124` must not be described as a storage offset without evidence.
