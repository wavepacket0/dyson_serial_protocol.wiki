# Framing

The frame envelope is shared across V10, V11, and V15 — the same structure is used by all generations.

## Delimiters

Every frame starts and ends with `0x12`:

```
0x12 [content] 0x12
```

All ~6,800+ frames across 4 independent captures (V11, V15, SV17 bidirectional (V11), V15 charging/running) confirm this without exception.

## Byte Stuffing (SLIP-Style Escaping)

Since `0x12` marks frame boundaries, it can't appear literally inside the frame content. It gets escaped using `0xDB` as an escape prefix:

| Byte needed in payload | Transmitted on wire |
|---|---|
| `0x12` | `0xDB 0xDE` |
| `0xDB` | `0xDB 0xDD` |

This technique is borrowed from SLIP (Serial Line Internet Protocol). SLIP also uses `0xDB` as the escape prefix. Dyson substitutes their own delimiter (`0x12` instead of SLIP's `0xC0`) but keeps the same escape structure.

## Length Field

After the opening `0x12`, the first 2 bytes are a length field stored little-endian:

```
0x12 [length LSB] [length MSB] [rest of frame...] 0x12
```

The value equals the total frame size minus 3 (the 3 excluded bytes are the opening `0x12` and the 2 length bytes themselves). So a length of 33 means 33 more bytes follow, including the closing `0x12`.

Example: `0x12 0x21 0x00 ...` — length = 0x21 = 33, total frame = 36 bytes.

## Command Byte

The byte immediately after the length field identifies the frame type:

```
0x12 [length LSB] [length MSB] [cmd] [payload...] 0x12
```

Each command byte defines what the payload contains and which checksum type is used. See [[Frame-Types]].

## Header Bytes

After the command byte, several header bytes identify protocol version, sender/receiver, and conversation turn:

```
0x12 [len_lo] [len_hi] [cmd] [version] [??] [source] [dest] [seq] [payload...] [checksum] 0x12
```

- **Version** (byte 3): `0x00` or `0x01` — two protocol versions observed. Frames with different versions have slightly different header structures.
- **Source/Dest** (bytes 5-6, version 1 only): identifies who sent the frame.
  - `0x01, 0x02` = vacuum sent to battery (authenticated endpoint)
  - `0x02, 0x01` = battery sent to vacuum (authenticated endpoint)
  - `0x03, 0x02` = vacuum sent to battery (unauthenticated endpoint)
  - `0x02, 0x03` = battery sent to vacuum (unauthenticated endpoint)
  - `0x03, 0x01` = battery responding to a version 0 request
- **Sequence** (byte 7): increments with each new request. The battery echoes the same sequence number in its response, pairing request to answer. Authenticated (0x53) uses odd seq, unauthenticated (0x63) uses even seq — same incrementing counter.

## Direction Detection

**Reliable method — source/dest bytes (byte5/byte6):**

For version 1 frames, bytes 5-6 encode source and destination:

| Byte5 | Byte6 | Direction | Channel |
|-------|-------|-----------|---------|
| 0x01 | 0x02 | vac→bat | Authenticated |
| 0x02 | 0x01 | bat→vac | Authenticated |
| 0x03 | 0x02 | vac→bat | Unauthenticated |
| 0x02 | 0x03 | bat→vac | Unauthenticated |
| 0x03 | 0x01 | bat→vac | Response to v0 request |
