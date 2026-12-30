# Atari HSIO recovery and emulator validation

Status: `TODO`

## Goal

Resolve the non-latency follow-ups retained from
[completed read-latency work](../completed/atari-native-read-latency.md), without
reopening its accepted speed improvements.

## Evidence and remaining work

The [owning HSIO report](../repos/fujinet-nio/docs/atari/hsio-report.md), log 024,
already compares lost command frames on the U1MB and library paths. Do not
repeat that completed observation as an unmet prerequisite.

- [ ] Explain the residual library timeouts not accounted for by firmware's
      lost-command-frame count, then validate any correction with bounded
      hardware runs and unchanged response integrity/retry behavior.
- [ ] Establish AltirraSDL/NetSIO `3F` support and exercise the emulated HSIO
      driver, or record the specific emulator blocker.
- [ ] Record evidence and owner acceptance. Keep device/protocol implementation
      notes in the owning repositories; do not change wire behavior in this review.
