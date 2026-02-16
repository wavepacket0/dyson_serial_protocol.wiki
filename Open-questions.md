
1. **0x53 payload-dependent init**: The 0x53 init depends on payload content beyond seq (confirmed by constant XOR deltas between two payload profiles). With only 2 profiles in available captures, the specific payload bytes feeding the init cannot be determined. Same pattern as the 0x82 data[11] dependency — likely a GF(2)-affine function of one or more TLV content bytes. See [[CRC#per-type-crc-init-values]].

2. **0x63 matrix bits 0 and 7**: Seq range 0x0C–0x68 covers bits 2–6 well. Bits 0, 1, and 7 have limited coverage. A capture with odd seq or seq ≥ 0x80 would fully resolve these columns.

3. **0x5C undetermined matrix columns**: The 0x5C init matrix was extracted for 3 contributing payload positions (data[13], data[18], data[25]), but only 7 unique frames exist — rank 5/24. Matrix columns for data[13] bits 0–2, data[18] bits 2/4–7, and data[25] bits 1–7 are undetermined. More diverse battery telemetry readings would fill the gaps.

6. ~~**TLV payload decoding**~~ **PARTIALLY RESOLVED (see [[TLV-Payload]])**: TLV encoding format decoded (proprietary, not protobuf). Tag-to-property mapping established for 0xC1 telemetry (6 tags) and 0x2B config (5 tags). Remaining unknowns: `0x0281` purpose, `0x0121` trigger condition, full 0x82 tag values (clone sends all zeros).

7. **CRC params for 0x19, 0xB6, 0xE4**: V15-only frame types. Don't match Dyson CRC-16 with any tested data range.

8. **0x31 (Wake) CRC**: 39 frames observed (V15), single CRC-16 per spec. CRC params not yet confirmed.

9. **Full startup handshake validation**: What does the vacuum check before accepting battery responses? See [[Startup-and-Operation]].

10. **0x82 M_d11 full column structure**: The data[11] matrix rows are currently single-bit (0x00/0x01) because only 2 values of data[11] exist (0x00 and 0x6F). More diverse payloads would reveal the full 8-bit column vectors. See [[CRC#verified-matrices]].

12. **0x0D25 voltage units**: Tag 0x0D25 is confirmed as a voltage measurement (by load-sag, recovery, and discharge behavior) but the exact unit/scaling is unknown. Genuine V15 at 80% SoC reports 8170; factor ~3.3 gives plausible mV per cell, but the same factor doesn't work for clone data. Possible raw ADC counts with BMS-specific calibration. Need more genuine captures at different SoC levels. See [[TLV-Payload#voltage-interpretation-tag-0x0d25]].

13. **0x0281 meaning**: Config tag 0x0281 in 0x2B responses takes values 0–18 across frames. Not correlated with any known parameter. Possibly battery chemistry code, cell count, or capability flags.

14. **0x0C25 interpretation**: Appears in 0x53 startup config frames with value 3845, alongside 0x0B25=4000 (cell max voltage). Could be current cell OCV, nominal voltage, or a charging parameter. Only 4 frames observed, all with the same value.

15. **Clone battery SoC accuracy**: Clone batteries report implausible SoC jumps (79% → 100% → 78.5% while voltage barely changes). All clone-sourced SoC values should be treated as potentially unreliable. The genuine pack (V15) shows stable SoC=80% across 48 frames — expected behavior.

16. **Init matrix origin**: What generates the per-frame-type GF(2) matrices? Just a curiosity, hardcoding them is enough for now.