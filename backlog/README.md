# Workspace backlog

This is the cross-repository work queue for the FujiNet-NIO workspace.

## Rules

- One Markdown file represents one coherent goal or deliverable.
- Keep detailed implementation notes in the repository that owns the code;
  keep this file focused on scope, order, dependencies, and acceptance.
- Keep durable cross-repository Amiga user and architecture documentation in
  `../docs/amiga/`; backlog files should contain actionable unchecked work.
- Use only these statuses: `TODO`, `IN PROGRESS`, `BLOCKED`, and `DONE`.
- A task is `DONE` only when its acceptance criteria are met, tests have been
  run where applicable, and the user has reviewed or accepted the result.
- Do not add speculative ideas to an active task. Create a new backlog item
  instead.
- When the whole goal is complete, move its file to `completed/` rather than
  leaving a long historical checklist in the active backlog.

The backlog is intentionally small: it is a Kanban-style coordination layer,
not a second source tree or a replacement for design documentation.

## Queue reconciliation — 2026-12-30

Reviewed against the owning repositories, recorded tests/acceptance and current
workspace goals. No implementation or new hardware test is implied by this
bookkeeping pass. The new [autoboot study](amiga-fujinet-autoboot.md) remains TODO.

Archived:

- [Amiga Bouncy World port](../completed/amiga-bounce-world-client.md): owner
  confirms delivery; original sound requirement is explicitly separated below.
- [Pico 2 W port](../completed/pico2w-port.md): owner confirms delivery; native
  tests and physical TLS/memory/USB/network results are recorded.
- [Amiga Config port](../completed/amiga-nio-config.md): merged port and recorded
  WB1.3/3.1/3.2 guest acceptance; shared media rules remain a separate task.
- [Atari read latency](../completed/atari-native-read-latency.md): already DONE;
  unrelated recovery/emulator observations are separated below.

The remaining files are retained for these specific reasons. This is a dated
review snapshot; each linked task owns its current checklist.

| Active goal | Why it stays |
|---|---|
| [Faster Amiga backends](amiga-faster-backends.md) | Accepted software contract; physical backend/parity acceptance remains. |
| [Autoboot study](amiga-fujinet-autoboot.md) | New owner scope; emulation/reset assessment not yet executed. |
| [HDF/RDB](amiga-hdf-rdb-support.md) | Partition/media implementation and acceptance still open. |
| [38400 reliability](amiga-rs232-38400-reliability.md) | Genuine cause=7 DiskDevice recovery hardware evidence still required. |
| [Shared media fit](amiga-shared-media-fit.md) | Config still carries its own classifiers/version rules. |
| [Zorro/A500 bring-up](amiga-zorro-usb-bringup.md) | R6 routing and physical bus integration are incomplete; USB feasibility is accepted. |
| [Atari link order](atari-compact-link-order.md) | Explicit assembly order still exists in config build.mk. |
| [Atari HSIO recovery](atari-hsio-recovery-validation.md) | Extracted existing residual-timeout/emulator work; latency goal is complete. |
| [Build follow-ups](build-orchestration-followups.md) | Public listing exists; non-executing planner and alias audit remain. |
| [BWC fetch latency](bwc-amiga-fetch-latency-and-interpolation.md) | Interpolation accepted; separate latency-reduction measurement remains. |
| [BWC capabilities](bwc-client-capabilities.md) | Decoder/registration implemented; visible rotation acceptance remains. |
| [BWC Linux clients](bwc-linux-clients.md) | Repeat live hardware soak and gallery acceptance remain explicitly open. |
| [BWC Amiga sound](bwc-amiga-sound.md) | Extracted original requirement; current sound functions are empty. |
| [C64 IEC](c64-iec-nio.md) | Marked the three merged reviews done; hardware/write/media/recovery scope remains. |
| [Disk tooling](disk-image-tooling-cleanup.md) | Shared implementation/conformance decision and acceptance not recorded. |
| [FujiBlast](fujiblast-amiga-nio.md) | Explicit user acceptance and physical driver/game retests remain. |
| [IEC remount](iec-drive-remount-open-channels.md) | Stale open-channel behavior and its regression tests remain unresolved. |
| [MS-DOS bootstrap](msdos-serial-bootstrap.md) | Recent partial hardware success does not close end-to-end bootstrap acceptance. |
| [NIO broker](nio-broker.md) | Only Stage 5 remains; accepted migration stages must not be reopened. |
| [Palm](palm-hotsync.md) | Calendar conduit and complete Palm client/real NetSync acceptance remain. |
| [Containers](toolchain-containers.md) | Common pinned toolchain wrapper and clean-container acceptance remain. |
| [Wi-Fi clients](wifi-network-configuration.md) | Service and Amiga UI exist; cross-platform command/UI adoption remains. |

Verification for this documentation change: allowed-status/queue-index checks,
archive/source-link checks, changed local Markdown-link resolution,
unchanged autoboot-file hash, and `git diff --check`. Product tests were not
rerun; completion records cite the existing results and preserve their limits.
