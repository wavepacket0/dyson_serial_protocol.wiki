## Startup Sequence (V11)

Observed in SV17 bidirectional capture (V11):

1. Battery sends 0x31 (wake) — announces it's alive
2. Battery sends 0x3E v0 then 0x3E v1 (handshake, battery-initiated)
3. Vacuum begins 0x53/0x63 polling (without waiting for handshake completion)
4. Vacuum sends 0x3E (handshake query)
5. Battery sends 0xFC (handshake response)
6. Steady-state: alternating 0x53/0xC1 + 0x63/0x82 pairs, 0xAE/0x5C heartbeats, 0xE6 keepalive frames

## Startup Sequence (V15)

The V15 startup has not been fully captured, but differs from V11 in the handshake and steady-state frame types:

1. Battery sends 0x31 (wake) — same as V11
2. Vacuum and battery exchange 0x19/0xB6 handshake pairs (V15-specific, replaces V11's 0x3E/0xFC)
3. Vacuum sends 0xE4 config request; battery responds with 0x2B (config) and 0x4B (firmware version)
4. Battery sends 0x53 startup config frames with response entries (profile 0x25 — carries cell voltage limits)
5. Steady-state: 0x53/0xC1 polling + 0xAE/0x5C heartbeats (no 0x63/0x82 unauthenticated channel, no 0xE6 keepalive)

The exact ordering and timing of steps 2–4 is not fully confirmed — V15 captures may not include the very first frames after battery insertion.

See [[Frame-Types]] for details on each frame type.

## Protocol State Machine (V11)

The V11 vacuum sends 0x53 + 0x63 as a pair. If no 0xC1 response arrives, the vacuum retries 0x53 up to 5 times (48.5ms interval), then increments seq and moves on. Clone batteries respond on the unauthenticated channel (0x63→0x82) only, never sending 0xC1. The vacuum still runs normally, accepting the unauthenticated communication.

## Protocol State Machine (V15)

The V15 vacuum sends only 0x53 (no 0x63 unauthenticated channel). The retry behavior for missing 0xC1 responses has not been characterized from available captures. The V15 also lacks 0xE6 keepalive frames — heartbeat polling (0xAE/0x5C) appears to serve this role instead.

## V10 Compatibility Note

The V10 protocol is dramatically simpler. A third-party V10 battery only needs to send a small set of hardcoded messages (3 frame types: 0x01 startup, 0xE6 periodic poll, 0x49 ack) at 75 ms intervals — no vacuum-initiated polling, no authentication, no challenge-response. The battery drives all communication on the unauthenticated channel (`src=0x03 dst=0x02`). The V11/V15 protocol is a complete redesign that reuses the same framing layer (SLIP, header format, CRC polynomial) but replaces essentially everything above it.