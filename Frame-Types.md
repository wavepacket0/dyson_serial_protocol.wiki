## Summary Table

| Cmd | Direction | Endpoint | Purpose | CRC | Pairing | Model |
|-----|-----------|----------|---------|-----|---------|-------|
| 0x53 | vac→bat | 0x01→0x02 | Property request / battery config push (odd seq) | Dual CRC-16 | → 0xC1 | V11 + V15 |
| 0xC1 | bat→vac | 0x02→0x01 | Battery telemetry response (SoC, voltage, current) | CRC-32 | ← 0x53 | V11 + V15 |
| 0x63 | vac→bat | 0x03→0x02 | Unauthenticated property request (even seq) | Dual CRC-16 | → 0x82 | V11 only |
| 0x82 | bat→vac | 0x02→0x03 | Unauthenticated telemetry response | Dual CRC-16 | ← 0x63 | V11 only |
| 0xAE | vac→bat | 0x01→0x03 | Heartbeat poll (service 0x11, 1 s interval) | Single CRC-16 | → 0x5C | V11 + V15 |
| 0x5C | bat→vac | 0x03→0x01 | Heartbeat response (service 0x11, 600–660 ms) | Single CRC-16 | ← 0xAE | V11 + V15 |
| 0xE6 | vac→bat | 0x01→0x02 | Keepalive/ping (fixed prefix `06 03 00 16`) | Single CRC-16 | Standalone | V11 only |
| 0x3E | vac→bat | varies | Config request (service 0x13, queries limits) | CRC-32 | → 0xFC | V11 only |
| 0xFC | bat→vac | 0x02→0x01 | Config response (service 0x13) | CRC-32 | ← 0x3E | V11 only |
| 0x86 | vac→bat | — | Unknown (V11 periodic) | — | → 0xCC | V11 only |
| 0xCC | bat→vac | — | Unknown (V11 periodic response) | — | ← 0x86 | V11 only |
| 0xE4 | vac→bat | — | Config request (service 0x13, V15) / Firmware info (V11) | CRC-32 | → 0x2B | V11 + V15 |
| 0x2B | bat→vac | — | Config response (service 0x13, V15) | CRC-32 | ← 0xE4 | V15 only |
| 0x4B | bat→vac | — | Firmware version (ASCII string) | CRC-32 | Standalone | V15 only |
| 0x19 | vac→bat | — | Unknown (V15 handshake/startup) | — | → 0xB6 | V15 only |
| 0xB6 | bat→vac | — | Unknown (V15 handshake/startup response) | — | ← 0x19 | V15 only |
| 0x31 | both | — | Wake | Single CRC-16 | Startup | V11 + V15 |
| 0x49 | bat→vac | — | Handshake ack | — | ← 0x31 | V11 only |

The vacuum and battery take turns — the vacuum sends a request, the battery replies. They're matched by the sequence byte. The vacuum increments seq with each new request; the battery echoes it back.

For CRC algorithm details and init derivation, see [[CRC]]. For TLV payload structure, see [[TLV-Payload]].

---

## 0x53 — Authenticated Data Request (vac→bat, V11 + V15)

```
21 00 53 01 c0 01 02 01 02 10 00 81 02 10 01 21 02 10 0d 25 02 10 02 22 02 10 05 81 02 10 06 81 ff d4 51 86
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `21 00` = 33 |
| Command | 2 | `53` |
| Version | 3 | `01` |
| Constant | 4 | `c0` |
| Source/Dest | 5-6 | `01 02` (vac→bat) |
| Sequence | 7 | Variable (odd: 0x01, 0x03, 0x05...) |
| TLV payload | 8-31 | Request parameters |
| Hi2 CRC-16 | 32-33 | Seq-derived init (see [[CRC#verified-matrices]]), covers payload[0:-4] |
| Lo2 CRC-16 | 34-35 | Constant `init=0x396F` (reflected: `0xF69C`), covers payload[0:-2] |

Total: 36 bytes.
So far there are 4 failures, from a different payload profile (data[11]=0x25 vs 0x81): the hi2/lo2 init also depends on payload bytes beyond seq, producing constant XOR deltas, more data is needed to fully recover the matrix. The seq-only matrix was re-derived from 251 unique seq values spanning the full 0x00–0xFF range.

---

## 0xC1 — Authenticated Status Response (bat→vac, V11 + V15)

```
38 00 c1 01 c0 02 01 05 01 10 00 81 01 00 00 01 10 01 21 01 00 00 01 10 0d 25 02 00 fe 22 01 10 02 22 04 00 00 00 00 00 01 10 05 81 02 00 96 1c 01 10 06 81 01 00 01 69 fc e0 00
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `38 00` = 56 |
| Command | 2 | `c1` |
| Version | 3 | `01` |
| Constant | 4 | `c0` |
| Source/Dest | 5-6 | `02 01` (bat→vac) |
| Sequence | 7 | Echoes corresponding 0x53 seq |
| TLV payload | 8-55 | Battery status data |
| CRC-32 | 56-59 | ISO-HDLC, data=payload[3:-4] |

Total: 59 bytes.

---

## 0x63 — Unauthenticated Status Request (vac→bat, V11 only)

```
2b 00 63 01 c0 03 02 0c 00 08 02 10 00 11 02 10 10 80 02 10 01 80 02 10 05 80 02 10 06 80 02 10 08 80 02 10 08 81 02 10 02 80 0f 7d 7d a9
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `2b 00` = 43 |
| Command | 2 | `63` |
| Version | 3 | `01` |
| Constant | 4 | `c0` |
| Source/Dest | 5-6 | `03 02` (vac→bat, unauthenticated) |
| Sequence | 7 | Variable (even: 0x02, 0x04, 0x06...) |
| TLV payload | 8-39 | Request parameters |
| Hi2 CRC-16 | 40-41 | Seq-derived init (variable), covers payload[0:-4] |
| Lo2 CRC-16 | 42-43 | Seq-derived init (variable), covers payload[0:-2] |

Total: 46 bytes. Both CRC inits are variable and GF(2)-linear in seq.

---

## 0x82 — Unauthenticated Status Response (bat→vac, V11 only)

```
47 00 82 00 c0 02 03 0c 01 08 00 00 00 01 10 00 11 01 00 00 01 10 10 80 01 00 02 01 10 01 80 01 00 01 01 10 05 80 01 00 00 01 10 06 80 01 00 00 01 10 08 80 01 00 00 01 10 08 81 02 00 00 00 01 10 02 80 01 00 00 16 20 02 3a
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `47 00` = 71 |
| Command | 2 | `82` |
| Version | 3 | `00` |
| Constant | 4 | `c0` |
| Source/Dest | 5-6 | `02 03` (bat→vac, unauthenticated) |
| Sequence | 7 | Echoes corresponding 0x63 seq |
| TLV payload | 8-67 | Battery status data |
| Hi2 CRC-16 | 68-69 | Init derived from seq + data[11], covers payload[0:-4] |
| Lo2 CRC-16 | 70-71 | Init derived from seq + data[11], covers payload[0:-2] |

Total: 74 bytes. Dual CRC-16 with both variable init.

**Init depends on both seq AND data[11]:** Unlike 0x53/0x63 where init is purely seq-derived, the 0x82 init is a GF(2)-affine function of two input bytes: the seq byte (data[7]) and the TLV sub-id byte (data[11]). Two payload profiles observed: data[11]=0x00 (24 frames, seq 0x0C–0x2A) and data[11]=0x6F (38 frames, seq 0x2C–0x68). The decomposed matrix model `init = M_seq * seq XOR M_d11 * data[11] XOR C` verifies all 62 frames (see [[CRC#verified-matrices]]).

Clone batteries respond on this channel only (never 0xC1). The vacuum continues polling.

---

## 0xAE — Heartbeat Poll (vac→bat, V11 + V15)

```
16 00 ae 00 c0 01 03 01 07 10 11 00 82 40 42 0f 00 02 10 00 81 c5 6a e2 0b
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `16 00` = 22 |
| Command | 2 | `ae` |
| Version | 3 | `00` |
| Constant | 4 | `c0` |
| Payload | 5-22 | Static (identical across all 326 occurrences) |
| CRC-16 | 23-24 | Constant `init=0xAC05`, data=payload[0:-2] |

Total: 25 bytes. Only 1 unique frame despite 326 occurrences — a periodic status query with no state variation.

---

## 0x5C — Heartbeat Response (bat→vac, V11 + V15)

```
1b 00 5c 01 c0 03 01 01 08 10 11 01 82 c0 27 09 00 00 00 01 10 00 81 01 00 00 ef 5f c3 1e
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `1b 00` = 27 |
| Command | 2 | `5c` |
| Version | 3 | `01` |
| Constant | 4 | `c0` |
| Source/Dest | 5-6 | `03 01` |
| Sequence | 7 | `01` |
| TLV payload | 8-27 | Battery status data |
| CRC-16 | 28-29 | Payload-derived init: `init = M_d13 × data[13] ⊕ M_d18 × data[18] ⊕ M_d25 × data[25] ⊕ 0x5B7B`, data=payload[0:-2] |

Total: 30 bytes.

The 0x5C init is a GF(2)-linear function of 3 payload byte positions. All observed frames have seq=0x01 (constant). Contributing positions are data[13] (battery voltage/state), data[18], and data[25]. Positions data[14], data[15], data[26], data[27] also vary but have zero contribution to init (confirmed by algebraic solving). Partial model — rank 5/24, matrix columns for unobserved input bits are undetermined. See [[CRC#verified-matrices]] for matrices.

---

## 0xE6 — Keepalive/Ping (vac→bat, V11 only)

```
0d 00 e6 01 c0 01 02 03 06 03 00 16 fc ad 54 9e
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `0d 00` = 13 |
| Command | 2 | `e6` |
| Version | 3 | `01` |
| Constant | 4 | `c0` |
| Source/Dest | 5-6 | `01 02` (vac→bat) |
| Sequence | 7 | Variable |
| Payload | 8-13 | Keepalive data: fixed prefix `06 03 00 16` + 2 variable bytes |
| CRC-16 | 14-15 | Seq-derived init, data=payload[0:-2] |

Total: 16 bytes.

---

## 0x3E — Configuration Request (vac→bat, V11 only)

```
20 00 3e 00 c0 01 03 01 07 10 13 02 10 00 81 02 10 02 81 02 10 01 02 02 10 15 81 02 10 14 81 e7 f3 d3 c0
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `20 00` = 32 |
| Command | 2 | `3e` |
| Version | 3 | `00` |
| Constant | 4 | `c0` |
| Payload | 5-31 | Service prefix `07 10 13` + request entries for config tags |
| CRC-32 | 32-35 | ISO-HDLC, data=payload[3:-4] |

Total: 35 bytes.

The payload begins with service prefix `07 10 13` (direction=request, service=config), followed by request entries for tags: `0x0081`, `0x0281`, `0x0102`, `0x1581`, `0x1481`. The battery responds with 0xFC carrying the corresponding values.

---

## 0xFC — Configuration Response (bat→vac, V11 only)

```
27 00 fc 01 c0 03 01 01 08 10 13 01 10 00 81 01 00 00 01 10 02 81 02 00 00 00 01 10 01 02 04 00 c0 27 09 00 01 00 a2 17 35 5c
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `27 00` = 39 |
| Command | 2 | `fc` |
| Version | 3 | `01` |
| Payload | 4-37 | Service prefix `08 10 13` + response entries with config values |
| CRC-32 | 38-41 | ISO-HDLC, data=payload[3:-4] |

Total: 42 bytes.

The payload begins with service prefix `08 10 13` (direction=response, service=config). Response entries carry: `0x0081`=0, `0x0281`=0, `0x0102`=600000 (heartbeat interval in μs). Tags `0x1581`/`0x1481` (voltage limits) are absent in this response — they appear only in the V15 0x2B response.

---

## 0x2B — Configuration Response (bat→vac, V15 only)

```
2b frame: 08 10 13 01 10 02 81 02 00 12 00 01 10 01 02 04 00 20 12 0a 00 01 10 15 81 02 00 d8 72 01 10 14 81 02 00 76 48 01 00
```

| Field | Bytes | Value |
|-------|-------|-------|
| Command | 2 | `2b` |
| TLV payload | 8-N | Service prefix `08 10 13` + response entries |
| CRC-32 | last 4 | ISO-HDLC, data=payload[3:-4] |

**Payload structure:** Service prefix `08 10 13` (direction=response, service=config), then response entries for `0x0281`=18, `0x0102`=660000, `0x1581`=29400, `0x1481`=18550. See [[TLV-Payload#property-table--0x2b-configuration]] for interpretations.

The V15 equivalent of the V11's 0xFC response — both respond to 0x3E/0xE4 config requests.

---

## 0x4B — Firmware Version (bat→vac, V15 only)

```
4b frame: 07 03 16 30 32 34 38 4a 42 2e 30 30 2e 30 33 2e 30 30 32 2e 30 30 30 38
```

| Field | Bytes | Value |
|-------|-------|-------|
| Command | 2 | `4b` |
| Payload prefix | 8-10 | `07 03 16` |
| ASCII string | 11-N | Firmware version |
| CRC-32 | last 4 | ISO-HDLC, data=payload[3:-4] |

**Payload:** After the 3-byte prefix `07 03 16`, the remaining bytes are an ASCII firmware version string. Observed: `"0248JB.00.03.002.0008"`.

---

## 0x31 — Wake (bat→vac, V11 + V15)

```
1a 00 31 00 c0 ff 03 00 00 20 00 00 00 00 00 00 00 00 00 00 00 00 10 00 ff 06 da ee 2d
```

| Field | Bytes | Value |
|-------|-------|-------|
| Length | 0-1 | `1a 00` = 26 |
| Command | 2 | `31` |
| Version | 3 | `00` |
| Payload | 4-27 | Wake/boot data |
| CRC-16 | 28-29 | Not fully analyzed (only 1 frame) |

Total: 29 bytes.

Battery sends at startup before handshake.
