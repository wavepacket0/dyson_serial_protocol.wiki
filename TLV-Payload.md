Frames carry a **Dyson proprietary TLV encoding**. The encoding uses fixed 2-byte markers and 2-byte tag IDs.

## TLV Entry Format

Two entry types exist, distinguished by the first byte:

**Response entry (value-carrying):**

```
01 10 [tag_hi] [tag_lo] [data_len] 00 [data_bytes...]
```

- `01 10` = response entry marker
- Tag = `(tag_hi << 8) | tag_lo` — 16-bit property identifier
- `data_len` = number of value bytes following the `00` separator
- `00` = separator (always zero)
- Data is little-endian for multi-byte integers

**Request entry (tag-only, no value):**

```
02 10 [tag_hi] [tag_lo]
```

- `02 10` = request entry marker
- Tag = `(tag_hi << 8) | tag_lo` — identifies which property to read
- No length or data bytes

## Service Prefix

Some frame types prepend a 3-byte service header before the TLV entries:

```
[dir] 10 [service_id]
```

| dir | Meaning |
|-----|---------|
| `07` | Request direction (vacuum → battery) |
| `08` | Response direction (battery → vacuum) |

| service_id | Service |
|------------|---------|
| `0x11` | Heartbeat |
| `0x13` | Configuration / extended properties |

Frame types **with** service prefix: 0x3E, 0x2B, 0xFC, 0xAE, 0x5C.

Frame types **without** service prefix (entries start immediately): 0x53, 0xC1.

## Heartbeat Sub-payload

After the `[dir] 10 11` service prefix, heartbeat frames (0xAE/0x5C) carry:

```
[status] 82 [interval: 4 bytes LE] [trailing TLV entries...]
```

- `status`: `0x00` in requests, `0x01` in responses
- `82` = heartbeat data type marker
- Interval: microseconds between heartbeats (LE32). Values observed: `1000000` (1s) in 0xAE, `600000`/`660000` (600–660ms) in 0x5C, `15000` (15ms), `0` (disabled)

## Special Payloads

**0xE6 (keepalive):** Fixed 4-byte prefix `06 03 00 16` followed by 2 variable bytes (unknown purpose — possibly a counter or nonce). No TLV entries.

**0x4B (firmware version):** `07 03 16` prefix followed by ASCII string. Observed: `"0248JB.00.03.002.0008"`.

## Tag Encoding

Tags are 16-bit values encoded as `(index << 8) | category`. The low byte groups properties by measurement type:

| Category (low byte) | Meaning | Known tags |
|---------------------|---------|------------|
| `0x81` | Status / state | 0x0081, 0x0281, 0x0581, 0x0681, 0x0881, 0x1481, 0x1581 |
| `0x80` | Unauthenticated status | 0x0180, 0x0280, 0x0580, 0x0680, 0x0880, 0x1080 |
| `0x25` | Voltage | 0x0B25, 0x0C25, 0x0D25 |
| `0x22` | Current | 0x0222 |
| `0x21` | Flags | 0x0121 |
| `0x11` | Device info | 0x0011 |
| `0x02` | Timing / intervals | 0x0102 |

The `0x80` tags in 0x63/0x82 (unauthenticated channel) mirror the `0x81` tags in 0x53/0xC1 (authenticated channel) with the same high-byte index.

---

## Property Table — 0xC1 Telemetry (response to 0x53)

These properties are polled every ~660ms by the vacuum and returned in each 0xC1 response:

| Tag | Bytes | LE type | Range observed | Interpretation | Confidence |
|-----|-------|---------|----------------|----------------|------------|
| `0x0081` | 1 | uint8 | 0–1 | Toggle flag, alternates each poll cycle | Medium — purpose unclear, possibly heartbeat ack |
| `0x0121` | 1 | uint8 | 0–1 | Flag B — mostly 0, occasionally 1 | Low — rare, purpose unknown |
| `0x0D25` | 2 | uint16 | 8170–9704 | **Pack voltage** (scaled, see [Voltage Interpretation](#voltage-interpretation-tag-0x0d25)) | High — confirmed by load sag behavior |
| `0x0222` | 4 | uint32 | 0–4594 | **Discharge current** in mA | High — correlates with motor on/off |
| `0x0581` | 2 | uint16 | 150–10000 | **State of Charge** in 0.01% units (100.00% = 10000) | High — tracks discharge |
| `0x0681` | 1 | uint8 | 1 | **Battery present** flag (always 1) | High |

## Property Table — 0x2B Configuration (response to 0x3E, service 0x13)

Sent at startup, queried by vacuum via 0x3E request:

| Tag | Bytes | LE type | Value observed | Interpretation | Confidence |
|-----|-------|---------|----------------|----------------|------------|
| `0x0081` | 1 | uint8 | 0 | Flag (zero at init) | Low |
| `0x0281` | 2 | uint16 | 0–18 | Unknown — possibly battery type or chemistry code | Low |
| `0x0102` | 4 | uint32 | 600000 / 660000 | **Heartbeat interval** in microseconds | High — matches observed 0x5C timing |
| `0x1581` | 2 | uint16 | 29400 | **Max pack voltage** in mV (= 7 × 4200 mV) | High — confirms 7S configuration |
| `0x1481` | 2 | uint16 | 18550 | **Min cutoff voltage** in mV (= 7 × 2650 mV) | High — standard LiNMC cutoff |

Note: 0x1581/0x1481 only appear in 0x2B responses (V15 charging capture), not in 0xFC (SV17 bidir, V11). The V11 0xFC response contains only 0x0081, 0x0281, and 0x0102.

## Property Table — 0x53 Startup Config (battery → vacuum, profile 0x25)

Four 0x53 frames at startup carry response entries (value-bearing `01 10` markers) instead of the usual request entries. Observed only in V15 charging capture:

| Tag | Bytes | LE type | Value | Interpretation | Confidence |
|-----|-------|---------|-------|----------------|------------|
| `0x0B25` | 2 | uint16 | 4000 | Cell charge voltage limit (4.000 V) | Medium |
| `0x0C25` | 2 | uint16 | 3845 | Cell reference voltage (3.845 V) | Low — may be current OCV |
| `0x1481` | 2 | uint16 | 18550 | Min cutoff voltage in mV (same as config) | High |

## 0x82 Unauthenticated Telemetry

The 0x82 response mirrors 0xC1 structure using `0x__80` category tags instead of `0x__81`. Clone batteries respond only on this channel. In available captures, all values from the clone battery are zero — **the clone battery firmware does not populate unauthenticated telemetry**.

---

## Voltage Interpretation (Tag 0x0D25)

Tag 0x0D25 is definitively a **voltage measurement**, confirmed by three behavioral tests:

1. **Load sag**: Value drops when current increases (_capture_v11_no_filter.txt_, V11: 8958 → 8618 at 2–4 A discharge)
2. **Recovery**: Value rises at zero current (genuine V15: 8170 → 8183 over ~30 s)
3. **Monotonic decline**: Value slowly decreases during discharge (9704 → 9678 over 757 frames)

Temperature would _increase_ under load, ruling out the only other plausible interpretation.

**Unit scaling is unresolved.** No single multiplier produces consistent millivolt values across all data sources:

| Source | 0x0D25 range | SoC | × 3.0 → mV/cell | × 3.3 → mV/cell |
|--------|-------------|-----|-----------------|-----------------|
| Genuine (V15, trusted) | 8170–8183 | 80% | 3501 (low for 80%) | 3852 (plausible) |
| SV17 bidir (V11 clone) | 8618–8958 | 73–80% | 3693–3840 (plausible) | 4063–4210 (too high) |
| V15 clone | 9675–9704 | 79%* | 4146–4159 (plausible) | 4561–4575 (too high) |

*Clone SoC values are unreliable — the clone battery reports SoC jumping from 79% → 100% → 78.5% while voltage barely changes, indicating synthesized/fake SoC.

The genuine V15 at 80% SoC reports 8170. With × 3.3: 26961 mV pack / 3852 mV per cell — consistent with NMC chemistry at 80% SoC. But the same factor doesn't work for clone data, suggesting either different BMS calibration or raw ADC values without universal scaling.

**Conclusion:** 0x0D25 carries a voltage-proportional value. The exact physical unit likely depends on the BMS firmware or ADC calibration. More genuine captures at different SoC levels are needed to determine the scaling. The safe scaling factor, as of now, is `3.3`, derived from genuine V15.
