Every frame ends with a checksum just before the closing `0x12`. The checksum type depends on the command byte (i.e. on the type of the frame).

## CRC-32/ISO-HDLC (4 bytes)

Used by: 0xC1, 0x3E, 0xFC (V11), 0x2B, 0x4B (V15).

Standard parameters — any CRC-32 library works:

```
poly=0x04C11DB7, init=0xFFFFFFFF, refin=true, refout=true, xorout=0xFFFFFFFF
```

Data range: `payload[3:-4]` (skip length+cmd, last 4 bytes = CRC32, stored LE).


## CRC-16/Dyson (2 or 4 bytes)

Used by: 0x53, 0x63, 0x82, 0xAE, 0x5C, 0xE6, 0x31.

Dyson-proprietary polynomial not found in any public catalogue:

```
poly=0xC9A7, refin=true, refout=true
```

CRC16 values are stored little-endian. The init value varies by frame type — see per-type details below.

## Dual CRC-16 (4 bytes total)

Frame types 0x53, 0x63, and 0x82 carry TWO independent CRC-16 values stacked in the last 4 bytes:

```
[payload] [hi2: 2 bytes LE] [lo2: 2 bytes LE] 0x12
```

- **hi2** (`bytes[-4:-2]`): CRC16 of `payload[0:-4]`. Variable init, derived from seq byte (and possibly payload bytes) via GF(2) matrix.
- **lo2** (`bytes[-2:]`): CRC16 of `payload[0:-2]` (covers hi2). Init depends on frame type — constant for 0x53, variable for 0x63/0x82.

The lo2 CRC covers the hi2 bytes, providing integrity protection over the entire frame including the seq-derived CRC.

## Per-type CRC init values

| Frame | Model | CRC type | hi2 init | lo2 init | Verified | Source |
|-------|-------|----------|----------|----------|----------|--------|
| 0x53 | Both | Dual CRC-16 | Variable (seq-derived, see note) | Constant `init=0x396F` | 900/904 | PV genuine + PV clone (V11) + SV17 bidir (V11) + V15 chrg. 4 failures = different payload profile (data[11]=0x25 vs 0x81). |
| 0x63 | V11 | Dual CRC-16 | Variable (seq-derived) | Variable (seq-derived) | 54/54 | PV genuine + PV clone (V11) |
| 0x82 | V11 | Dual CRC-16 | Variable (seq+data[11] derived) | Variable (seq+data[11] derived) | 62/62 | PV genuine + PV clone (V11) |
| 0xAE | Both | Single CRC-16 | — | Constant `init=0xAC05` | 825/831 | SV17 bidir (V11) + V15 chrg (6 failures = wire corruption) |
| 0x5C | Both | Single CRC-16 | — | Variable (payload-derived: data[13], data[18], data[25]) | 823/823 | SV17 bidir (V11) + V15 chrg |
| 0xE6 | V11 | Single CRC-16 | — | Variable (seq-derived) | 36/36 | SV17 bidir only (V11, 0 in PulseView) |
| 0xC1 | Both | CRC-32 | — | — | 1552/1579 | PV genuine (V11) + SV17 bidir (V11) + V15 chrg (failures = wire corruption) |
| 0x3E | V11 | CRC-32 | — | — | 3/3 | SV17 bidir only (V11) |
| 0xFC | V11 | CRC-32 | — | — | 1/1 | SV17 bidir only (V11) |

**Note on 0x53 hi2:** The init is primarily seq-derived but also depends on payload content. With 900 frames from the dominant payload profile (data[11]=0x81) the seq-only matrix verifies perfectly. The 4 frames with data[11]=0x25 produce a constant XOR delta of `0xB8D5` (hi2) / `0x5C91` (lo2) relative to the seq-only model, confirming the init is GF(2)-affine in payload bytes beyond seq. Only 2 payload profiles exist in captures, insufficient to determine which payload bytes contribute.

---

## CRC-16 Init Derivation

Init values for variable-init CRC-16 frames are a **GF(2)-affine function** of one or more input bytes (typically seq, sometimes payload bytes):

```
init(inputs) = M * input_bits XOR constant
```

Where M is a matrix over GF(2), specific to each frame type and CRC position. For seq-only types, M is 16×8 (16-bit output, 8-bit seq input). For 0x82, M decomposes into two 16×8 matrices (one for seq, one for data[11]).

### Verified matrices

**0x53 hi2 (V11 + V15)**

Seq-derived init covers 251 unique seq values (full 0x00–0xFF range). 4 failures have a different payload profile (data[11]=0x25 vs 0x81), producing constant XOR deltas: init also depends on payload bytes beyond seq, but insufficient data to fully model. The vast majority of the captured CRCs are solved with the data below.

```
constant = 0x93DE
M_seq = [0x1D, 0x27, 0x52, 0xA4, 0x49, 0xF1, 0xE2, 0xC5,
         0x97, 0x4D, 0xE5, 0xA9, 0x52, 0xDA, 0xD6, 0xB1]
```

**0x53 lo2 (V11 + V15)**

Constant init (no matrix), verified constant across all 251 unique seq values and both payload profiles.
```
constant = 0xF69C   (catalogue form: 0x396F)
```

**0x63 hi2 (V11 only)**

```
constant = 0xF993
M_seq = [0x0E, 0x36, 0x12, 0x72, 0x30, 0x6C, 0x0C, 0x68,
         0x5E, 0x40, 0x54, 0x24, 0x48, 0x62, 0x6E, 0x06]
```

**0x63 lo2 (V11 only)**

```
constant = 0x98EF
M_seq = [0x5C, 0x40, 0x7A, 0x52, 0x24, 0x30, 0x62, 0x44,
         0x54, 0x52, 0x24, 0x32, 0x42, 0x20, 0x38, 0x2E]
```

Only seq varies in the 0x63 CRC range (no payload dependency observed). Seq range 0x0C–0x68 covers bits 2–6; bits 0, 1, 7 have limited coverage but matrix is consistent across all 47 unique seq values.

**0x82 hi2 (V11 only)**

Init depends on both seq AND data[11] (TLV sub-id byte). Decomposed as two 16×8 matrices:

```
init = M_seq * seq XOR M_d11 * data[11] XOR constant

constant = 0xCC64
M_seq = [0x10, 0x5A, 0x3A, 0x1E, 0x3E, 0x70, 0x7E, 0x16,
         0x54, 0x38, 0x06, 0x68, 0x24, 0x4A, 0x04, 0x06]
M_d11 = [0x01, 0x00, 0x01, 0x00, 0x01, 0x01, 0x01, 0x01,
         0x00, 0x00, 0x01, 0x01, 0x00, 0x01, 0x01, 0x00]
```

data[11] takes values 0x00 (24 frames) and 0x6F (38 frames). M_d11 rows are single-bit (0x00/0x01) because only 2 values of data[11] exist — more values would be needed to resolve the full 8-bit column structure.

**0x82 lo2 (V11 only)**

Same dual-input structure as hi2:

```
init = M_seq * seq XOR M_d11 * data[11] XOR constant

constant = 0xCDBD
M_seq = [0x74, 0x68, 0x26, 0x4E, 0x1C, 0x4E, 0x1C, 0x38,
         0x04, 0x0A, 0x60, 0x42, 0x72, 0x12, 0x26, 0x3A]
M_d11 = [0x00, 0x01, 0x01, 0x00, 0x01, 0x00, 0x00, 0x00,
         0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x00, 0x01]
```

**0xE6 (V11 only)**

```
constant = 0x89D3
M_seq = [0x1E, 0x23, 0x03, 0x5C, 0xE3, 0x82, 0x04, 0x08,
         0x0E, 0x59, 0xB2, 0x20, 0x40, 0x80, 0x1E, 0x22]
```

**0x5C (V11 + V15)**

Init depends on 3 payload byte positions (not seq, which is always 0x01):
`init = M_d13 × data[13] ⊕ M_d18 × data[18] ⊕ M_d25 × data[25] ⊕ constant`

```
constant = 0x5B7B
M_d13 = [0x20, 0x60, 0x48, 0x08, 0x68, 0x60, 0x00, 0x40,
         0x20, 0x20, 0x60, 0x60, 0x20, 0x28, 0x00, 0x20]
M_d18 = [0x00, 0x01, 0x01, 0x00, 0x01, 0x01, 0x00, 0x01,
         0x00, 0x01, 0x00, 0x00, 0x01, 0x00, 0x00, 0x01]
M_d25 = [0x01, 0x00, 0x00, 0x01, 0x00, 0x00, 0x01, 0x01,
         0x01, 0x00, 0x01, 0x01, 0x00, 0x01, 0x00, 0x01]
```

Partial model: only 7 unique payload profiles exist across all captures. Matrix columns for input bits that never varied are undetermined — data[13] bits 0–2, data[18] bits 2/4–7, data[25] bits 1–7. Positions data[14], data[15], data[26], data[27] also vary across frames but do NOT contribute to the init (verified all-zero columns).

Each frame type has its own matrix and constant — matrices differ completely between types (0-1/16 rows match pairwise).

**Note:** These constants are in reflected form as derived from the reflected CRC16 implementation. The matrices operate directly on the reflected init value.

### Algebraic init solving

To recover the init value for an unknown frame:

```
init = L^{-1}(expected XOR CRC(data, 0))
```

Where L is the 16x16 GF(2) init propagation matrix for the given data length. Do NOT use the naive shortcut `init = expected ^ crc_zero` — this only works when L(init) = init, which is rarely true.