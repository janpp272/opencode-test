# TICKET-003-01: ShootingState AppState with Muzzle Flash

## Epic: EPIC-003
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-003

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-003](../../epics/EPIC-003.md)
- **Requirements addressed**: REQ-003-01, REQ-003-02, REQ-003-03, REQ-003-04, REQ-003-05, REQ-003-06, REQ-003-07, REQ-003-09
- **Branch**: `ticket/EPIC-003-01` from `epic/EPIC-003`

## Description

Implement the shooting mechanic as a `ShootingState` AppState in the `com.fps.shooting` package. Left mouse button click triggers a visual muzzle flash using jME's `ParticleEmitter`. The effect is brief (<0.5 seconds), positioned relative to the camera's forward direction, and the emitter is reused (not recreated per click). A cooldown prevents firing faster than ~10 shots per second.

This ticket delivers the visual shooting feedback loop — the second half of the core FPS interaction (move + shoot). No hit detection, no projectiles, no ammo — just the visual effect proving the input-to-feedback pipeline works.

## Acceptance Criteria

- [ ] **AC-01**: `ShootingState` exists at `src/main/java/com/fps/shooting/ShootingState.java` and extends `BaseAppState`
- [ ] **AC-02**: Left mouse button click triggers a visible muzzle flash effect
- [ ] **AC-03**: The muzzle flash uses jME's `ParticleEmitter`
- [ ] **AC-04**: The flash effect is brief (< 0.5 seconds) and does not persist or accumulate
- [ ] **AC-05**: Clicking rapidly produces distinct flashes — no visual artifacts remain after effects end
- [ ] **AC-06**: The shooting input uses `InputManager.addMapping()` with a named constant (consistent with EPIC-002's input approach)
- [ ] **AC-07**: The muzzle flash appears in front of the player's view regardless of look direction (attached to camera-following node)
- [ ] **AC-08**: The `ParticleEmitter` is created once and re-triggered per shot (not instantiated per click)
- [ ] **AC-09**: A cooldown prevents firing faster than ~10 shots per second
- [ ] **AC-10**: `ShootingState` is registered with the application in `Main.simpleInitApp()` (after PlayerControlState)

## Technical Notes

- Use jME's `ParticleEmitter` for the muzzle flash. Configure particle count, lifetime, size, color (bright yellow/orange), and gravity to produce a brief burst effect.
- Attach the particle emitter to a `Node` that follows the camera. On each shot, call `emitter.emitAllParticles()` or `emitter.setNumParticles()` + `emitter.emitAllParticles()` to trigger the effect.
- Cooldown: Track time since last shot. Only allow firing when elapsed time exceeds the cooldown threshold (e.g., 0.1 seconds for ~10 shots/sec).
- SA guidance: Emitter reuse avoids GC pressure. Attach flash to a camera-following node, not a fixed world position. Registration order: WorldState → PlayerInputState → PlayerControlState → ShootingState.
- Input mapping: Add a named mapping like `"Shoot"` bound to `MouseInput.BUTTON_LEFT`.

## Dependencies

- TICKET-002-02 (needs camera, input system, and scene graph established by the player subsystem)
- TICKET-002-01 (needs scene/world to exist)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New capability (particle system usage), new AppState (ShootingState), new package (com.fps.shooting)
- **SA guidance**: Use ParticleEmitter for muzzle flash. Implement as BaseAppState (ShootingState). Reuse emitter instance — do not create per click. Attach to camera-following node. Registration order: last, after all player states. This approach is extensible for future weapon effects. See ADR-002.
- **SA consulted during implementation**: No — implementation followed SA guidance from refinement exactly (BaseAppState, ParticleEmitter reuse, camera-following Node, registration order). No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-003-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-003`
- **Ticket branch**: `ticket/EPIC-003-01`
- **Commit prefix**: `[TICKET-003-01]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The existing AppState pattern (PlayerInputState, PlayerControlState) provided a clear template for ShootingState — same lifecycle, same constant-exposure pattern, same test structure.
- ParticleEmitter's `setParticlesPerSec(0)` + `emitAllParticles()` pattern works cleanly for on-demand burst effects without continuous emission.
- Attaching the emitter to the root scene via `app.getViewPort().getScenes().get(0)` avoids needing to cast `app` to `SimpleApplication` to access `rootNode`.

### What didn't work / surprised me

- jME's ParticleEmitter requires explicit `setImagesX/Y` when using sprite-sheet textures like `flash.png` — omitting these would show the full sheet as a single frame.

### For future reference

- For future weapon effects (e.g., bullet tracers, impact sparks), the same reuse pattern applies: create the emitter once, configure it to not auto-emit, and trigger on demand.
- The camera-following Node pattern (repositioned each frame in `update()`) is reusable for any HUD-like 3D element (weapon model, crosshair geometry, etc.).
- The cooldown pattern (accumulate tpf, check threshold before firing) is a general-purpose rate limiter usable for any timed action.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (particle system approach, AppState architecture, emitter reuse — ADR-002)
