# Bouncy World Amiga collision/event sound

Status: `TODO`

## Goal

Finish the sound requirement separated from the
[accepted Amiga graphical port](../completed/amiga-bounce-world-client.md).
`repos/bounce-world-client-nio/src/amiga/sound.c` currently supplies empty
`init_sound`, `stop_sound` and `sound_collision` functions. No sound acceptance
is implied by closing the graphical port.

## Work and acceptance

- [ ] Implement event sounds using standard Amiga audio APIs; preserve UI,
      network responsiveness and clean shutdown/error handling.
- [ ] Run focused host checks where applicable, build wb31/wb32, and demonstrate
      audible events and resource cleanup in Amiberry.
- [ ] Obtain owner review before closing this follow-up.

Implementation and test details belong in the client repository. Rotation and
fetch latency remain separate existing backlog items.
