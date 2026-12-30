# FujiNet autoboot feasibility study

Status: `TODO`

## Goal

Determine whether an Amiga can boot directly from a local HDF selected in
FujiNet Config after a keyboard reset and a cold start, with DF0: empty and
no helper disk or preloaded driver. Identify any A500 R6 changes needed
before fabrication. Start with emulation.

## Scope and dependencies

- Report separately on the A500 R6 direct 86-pin side port, the A500 slot
  adapter used for testing, and Andy’s A2000 Zorro II cards by revision.
  Record unknowns where schematics or firmware are unavailable.
- Reuse [DiskDevice Phase 2](../completed/amiga-diskdevice-phase-2.md),
  the [media architecture](../docs/amiga/disk-media-architecture.md) and
  [Amiberry test workflow](../docs/amiga/amiberry-testing.md).
- Coordinate with [HDF/RDB support](amiga-hdf-rdb-support.md),
  [shared media rules](amiga-shared-media-fit.md) and
  [faster backends](amiga-faster-backends.md). A small read-only fixture
  is sufficient for initial experiments. Full partition support can follow.
- Defer network boot, physical DF0: emulation and arbitrary game ADF support.

## Work

- [ ] **AB01 — Reset and AutoConfig.** Trace the current R6 schematic.
      Model cold start and keyboard reset with the RP and ESP still powered.
      Give firmware only signals present on the board. Check whether the
      hardware inhibits bus access without notifying the RP. Compare the
      unchanged design with a simulated GPIO43 reset input, currently fed
      by a fixed configuration level. Test reset during I/O, stale waits,
      old address release and reassignment. Report before changing CAD.
- [ ] **AB02 — Emulated boot.** Identify the smallest Amiberry extension
      needed to expose a FujiNet device and its own 68k expansion ROM.
      Demonstrate discovery and boot from a uniquely marked read-only
      volume or document the first reproducible blocker. Disable emulator
      hard-drive shortcuts that could supply the boot driver.
- [ ] **AB03 — Compatibility and recovery.** Record results or explicit
      gaps for Kickstart 1.3, 2.x and 3.x. Check boot priority, two distinct
      saved selections, missing media, disabled autoboot and fallback.
      Assess whether holding A can bypass boot when the ESP stays powered.
- [ ] **AB04 — Hardware validation plan.** List what emulation cannot prove,
      including readiness at the first configuration read, bus timing, reset
      capture and electrical safety. Specify fixture and native-host checks
      per expansion type. Identify which decisions must precede fabrication.

## Exit criteria

- [ ] Publish the assessment in `docs/amiga/fujinet-autoboot-feasibility-study.md`
      with reproducible evidence, blockers and a recommendation per target.
      Distinguish simulated results from hardware observations.
- [ ] Record whether R6 needs a hardware change, can proceed unchanged, or
      needs a specific measurement before that decision. Link supporting
      evidence in the hardware repository.
- [ ] Obtain owner review. Track production implementation separately.
