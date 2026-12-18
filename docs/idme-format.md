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
| `+0` | 16 bytes | Name field | Strongly supported by observed record bytes and name lookup path; exact comparison helper remains to be decoded |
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
- **Name lookup wrapper — 0x1a8c:** Passes current record pointer and supplied name to helper 0x1c04.
- **Sequential lookup — 0x1b14:** Iterates through records, compares a supplied name, advances the iterator, and returns the matching value pointer.

This is sequential traversal of contiguous records, **not a linked list**.

## Name-comparison helper caveat

Address `0x1c04` begins with a Thumb-to-ARM state transition (`bx pc`). Disassembling the code after this address while forcing Thumb mode produces misleading instructions. The ARM-mode instructions still need decoding before documenting the exact name comparison behavior.

## Unknown metadata

A previously observed record had words `0x00000001` and `0x00000124` at the two metadata positions. Their meanings are not established. In particular, `0x124` must not be described as a storage offset without evidence.
