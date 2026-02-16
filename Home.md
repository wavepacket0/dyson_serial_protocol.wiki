# Dyson V10+ UART Protocol Specification

## Overview

This wiki documents the **proprietary UART serial protocol** used between Dyson V11 and V15 cordless vacuum cleaners and their battery packs. The protocol runs at 115200 baud (8N1) over a half-duplex UART connection and governs battery telemetry, configuration, and heartbeat polling.

The framing layer is conventional — SLIP-style byte stuffing, length-prefixed packets, CRC checksums — but the upper protocol is entirely Dyson-proprietary. Payloads use a custom TLV encoding (not protobuf), and frame integrity relies on a **non-standard CRC-16 polynomial** whose init values are dynamically derived from frame content. For certain frame types, the CRC-16 init is a **GF(2)-affine function of the sequence byte and/or payload bytes** (e.g., 0x82 uses both seq and data[11]; 0x5C uses three payload positions), computed via matrix multiplication over GF(2). This makes the CRC act as a lightweight frame-binding mechanism — not just error detection.

The goal of this project is to fully (at best!) document the protocol so that a third-party battery can communicate with a genuine Dyson vacuum. All findings are derived from logic-analyzer captures of genuine and clone hardware.

**Borrowed from existing standards:**

- SLIP-style byte stuffing (`0xDB` escape prefix, same escape codes) — directly from SLIP/PPP
- CRC-32/ISO-HDLC — standard algorithm used in Ethernet, ZIP, PNG
- Delimiter + length + command + payload + checksum + delimiter — generic embedded serial framing pattern
- Sequence-number request-response pairing — standard concept (TCP, HDLC, Modbus)

**Dyson-specific:**

- `0x12` as frame delimiter (ASCII DC2 — unusual choice, carried over from V10 series)
- Proprietary CRC-16 polynomial `0xC9A7` (not found in any public CRC catalogue)
- Dual CRC-16 with seq-derived (and/or payload-derived) init values for integrity/authentication
- Source/dest byte convention (`0x01` = vacuum endpoint, `0x02` = battery, `0x03` = unauthenticated endpoint)
- Two communication channels: authenticated (endpoint 0x01/0x02) and unauthenticated (endpoint 0x03)

### CRC notation

This document uses **CRC catalogue notation** (Greg Cook convention): normal-form poly, normal-form init, with explicit refin/refout flags. Example: `poly=0xC9A7, init=0x396F, refin=true, refout=true`. Code implementations use reflected-form constants (bit-reversed).

## Wiki Pages

| Page | Content |
|------|---------|
| [[Framing]] | SLIP delimiters, byte stuffing, header layout, direction detection |
| [[CRC]] | CRC-16/Dyson, CRC-32/ISO-HDLC, GF(2) init derivation, all matrices and constants |
| [[Frame-Types]] | Frame type table and per-frame detail (structure, CRC, data sources) |
| [[TLV-Payload]] | Proprietary TLV encoding, service prefixes, property tables, voltage interpretation |
| [[Startup-and-Operation]] | Startup sequence, protocol state machine, V10 compatibility |
| [[Open-Questions]] | Remaining unknowns and research gaps |

---

## Data Sources

Four independent captures are used in this analysis, listed in order of reliability:

1. V11 vacuum + genuine Dyson battery, 11.5s, 500 kHz, separate TX/RX channels (no half-duplex corruption). **Primary reference.** 100% CRC match on all frames.
2. V11 vacuum + 3rd-party clone battery, 7.4s, 500 kHz, separate TX/RX channels. Good for clone behavior analysis.
3. **SV17 bidirectional** — `capture_v11_sv17.txt`, V11 vacuum + Chinese SV17 clone battery (SV17 is a V11 battery type), half-duplex shared wire. ~14% CRC32 corruption on 0xC1 due to wire collisions. Supplementary source — used where PulseView captures lack coverage.
4. **V15 captures** — Multiple V15 vacuum captures (charging, handshake, running). Provides 0xAE/0x5C/0x53 frames with diverse seq values and V15-specific frame types (0x19, 0x2B, 0x4B, 0xB6, 0xE4).
5. **V11 captures** — Multiple V11 vacuum captures (`capture_v11_*.txt`). Provides V11-specific frame types (0x63, 0x82, 0x3E, 0xFC, 0xE6, 0x86, 0xCC).

### Model differences

The V11 and V15 share a common core protocol (0x53/0xC1 polling, 0xAE/0x5C heartbeat, 0x31 wake, SLIP framing, TLV encoding) but differ in supplementary frame types:

- **V11 only:** 0x63/0x82 (unauthenticated channel), 0x3E/0xFC (config handshake), 0xE6 (keepalive), 0x86/0xCC (unknown periodic), 0x49 (handshake ack)
- **V15 only:** 0x19/0xB6 (handshake/startup), 0x2B (config response), 0x4B (firmware version)
- **Both:** 0x53/0xC1 (authenticated polling), 0xAE/0x5C (heartbeat), 0x31 (wake), 0xE4 (config/firmware — different payload format per model)

### Frame type availability

| Type | Dir | Model | PV Genuine (V11) | PV Clone (V11) | SV17 Bidir (V11) | V11 Captures | V15 Captures |
|------|-----|-------|-----------|----------|------------|--------------|--------------|
| 0x53 | vac→bat | Both | 61 | 130 | 351 | 4,265 | 1,115 |
| 0xC1 | bat→vac | Both | 48 | 0 | 336 | 4,013 | 981 |
| 0x63 | vac→bat | V11 | 47 | 26 | 0 | 47 | 0 |
| 0x82 | bat→vac | V11 | 47 | 26 | 0 | 47 | 0 |
| 0xAE | vac→bat | Both | 0 | 0 | 326 | 3,979 | 1,064 |
| 0x5C | bat→vac | Both | 0 | 0 | 322 | 3,858 | 995 |
| 0xE6 | vac→bat | V11 | 0 | 0 | 65 | 25 | 0 |
| 0x3E | vac→bat | V11 | 0 | 0 | 3 | 13 | 0 |
| 0xFC | bat→vac | V11 | 0 | 0 | 1 | 0 | 0 |
| 0x86 | vac→bat | V11 | 0 | 0 | 0 | 171 | 0 |
| 0xCC | bat→vac | V11 | 0 | 0 | 0 | 158 | 0 |
| 0xE4 | both | Both | 0 | 0 | 0 | 2 | 68 |
| 0x2B | bat→vac | V15 | 0 | 0 | 0 | 0 | 15 |
| 0x4B | bat→vac | V15 | 0 | 0 | 0 | 0 | 17 |
| 0x19 | vac→bat | V15 | 0 | 0 | 0 | 0 | 61 |
| 0xB6 | bat→vac | V15 | 0 | 0 | 0 | 0 | 33 |
| 0x31 | both | Both | 0 | 5 | 1 | 6 | 85 |
| 0x49 | bat→vac | V11 | 0 | 1 | 0 | 2 | 0 |
