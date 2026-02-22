# TICKET-002-02: Player Input and First-Person Camera/Movement

## Epic: EPIC-002
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `backlog`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-002

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-002](../../epics/EPIC-002.md)
- **Requirements addressed**: REQ-002-03, REQ-002-04, REQ-002-05, REQ-002-06, REQ-002-07, REQ-002-08, REQ-002-09, REQ-002-10, REQ-002-12
- **Branch**: `ticket/EPIC-002-02` from `epic/EPIC-002`

## Description

Implement the complete player subsystem in the `com.fps.player` package using two AppStates:

1. **PlayerInputState**: Declares all named input mappings (WASD keys for movement, mouse axes for look) via `InputManager.addMapping()`. Defines named constants for movement speed and mouse sensitivity.

2. **PlayerControlState**: Implements the first-person camera and movement. Positions the camera at eye height, handles mouse look (yaw + pitch with pitch clamping to ~±89°), captures the mouse cursor, and processes WASD movement at constant speed using tpf (time-per-frame) for frame-rate independence. Movement is constrained to the ground plane (no flying, no falling through).

These two AppStates form the complete player subsystem. SA recommended combining them into a single ticket because input declarations and input handling are not independently testable — mappings without listeners produce no observable behavior.

## Acceptance Criteria

- [ ] **AC-01**: `PlayerInputState` exists at `src/main/java/com/fps/player/PlayerInputState.java` and extends `BaseAppState`
- [ ] **AC-02**: `PlayerControlState` exists at `src/main/java/com/fps/player/PlayerControlState.java` and extends `BaseAppState`
- [ ] **AC-03**: Input bindings use `InputManager.addMapping()` with named string constants — no hardcoded key checks in the update loop
- [ ] **AC-04**: Movement speed and mouse sensitivity are defined as named constants (e.g., `MOVE_SPEED`, `MOUSE_SENSITIVITY`), not magic numbers
- [ ] **AC-05**: Camera is positioned at eye height above the ground plane (first-person perspective)
- [ ] **AC-06**: Mouse movement controls camera direction — horizontal movement rotates yaw, vertical movement tilts pitch
- [ ] **AC-07**: Mouse cursor is captured (hidden and locked) during gameplay
- [ ] **AC-08**: Pitch is clamped to prevent the camera from flipping upside down (~-89° to +89°)
- [ ] **AC-09**: W moves forward (camera direction projected onto XZ plane), S moves backward, A strafes left, D strafes right
- [ ] **AC-10**: Movement speed is constant (no acceleration/deceleration) and frame-rate independent (uses tpf)
- [ ] **AC-11**: Player's vertical position stays constant at eye height — no flying or falling through the ground
- [ ] **AC-12**: Both AppStates are registered with the application in `Main.simpleInitApp()` (PlayerInputState before PlayerControlState)

## Technical Notes

- Do NOT use jME's built-in `FlyByCamera` — it's a debug tool, not suitable for FPS. Build a custom camera controller in PlayerControlState.
- Movement formula: `position += direction * speed * tpf` — ensures frame-rate independence.
- For movement direction, project the camera's forward vector onto the XZ plane (zero out the Y component and normalize). This prevents looking up/down from affecting movement speed.
- Strafing: Use the camera's left vector (cross product of up and forward) for A/D movement.
- Input mapping constants should be `public static final String` values (e.g., `"MoveForward"`, `"MoveBackward"`, `"MoveLeft"`, `"MoveRight"`, `"LookLeft"`, `"LookDown"`). Both AppStates reference the same constants.
- SA guidance on registration order: WorldState → PlayerInputState → PlayerControlState (states initialize in registration order in jME).
- Soft dependency on TICKET-002-01: functional testing requires the ground plane for visual verification of ground clamping and movement.

## Dependencies

- TICKET-001-02 (needs Main.java / SimpleApplication)
- TICKET-002-01 (soft dependency — ground plane needed for functional testing of ground clamping and movement)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Multiple modules within com.fps.player, new patterns (AppState input/control split, custom FPS camera)
- **SA guidance**: Combine PlayerInputState and PlayerControlState into a single ticket — they are not independently testable. Use named string constants for input mappings shared between the two states. Do NOT use FlyByCamera. Movement must be tpf-based. Project forward vector onto XZ plane for horizontal movement. Registration order: WorldState → PlayerInputState → PlayerControlState. See ADR-002.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-002-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-002`
- **Ticket branch**: `ticket/EPIC-002-02`
- **Commit prefix**: `[TICKET-002-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- _To be filled by DEV_

### What didn't work / surprised me

- _To be filled by DEV_

### For future reference

- _To be filled by DEV_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (AppState pattern, input/control split, FPS camera approach, registration order — ADR-002)
