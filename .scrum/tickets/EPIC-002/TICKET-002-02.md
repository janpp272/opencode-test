# TICKET-002-02: Player Input and First-Person Camera/Movement

## Epic: EPIC-002
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `done`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-001-02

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

- [x] **AC-01**: `PlayerInputState` exists at `src/main/java/com/fps/player/PlayerInputState.java` and extends `BaseAppState`
- [x] **AC-02**: `PlayerControlState` exists at `src/main/java/com/fps/player/PlayerControlState.java` and extends `BaseAppState`
- [x] **AC-03**: Input bindings use `InputManager.addMapping()` with named string constants — no hardcoded key checks in the update loop
- [x] **AC-04**: Movement speed and mouse sensitivity are defined as named constants (e.g., `MOVE_SPEED`, `MOUSE_SENSITIVITY`), not magic numbers
- [x] **AC-05**: Camera is positioned at eye height above the ground plane (first-person perspective)
- [x] **AC-06**: Mouse movement controls camera direction — horizontal movement rotates yaw, vertical movement tilts pitch
- [x] **AC-07**: Mouse cursor is captured (hidden and locked) during gameplay
- [x] **AC-08**: Pitch is clamped to prevent the camera from flipping upside down (~-89° to +89°)
- [x] **AC-09**: W moves forward (camera direction projected onto XZ plane), S moves backward, A strafes left, D strafes right
- [x] **AC-10**: Movement speed is constant (no acceleration/deceleration) and frame-rate independent (uses tpf)
- [x] **AC-11**: Player's vertical position stays constant at eye height — no flying or falling through the ground
- [x] **AC-12**: Both AppStates are registered with the application in `Main.simpleInitApp()` (PlayerInputState before PlayerControlState)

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
- **SA consulted during implementation**: No — implementation followed SA guidance from refinement (ADR-002) without deviation. No new libraries, patterns, or structural changes were introduced.

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-002-02]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [x] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in
- [x] Ticket status updated to `done`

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

- The input/control split worked cleanly: PlayerInputState owns mapping declarations and constants, PlayerControlState owns all listening and processing. The only coupling is through the `public static final` constants, which is intentional and clean.
- Using an `ALL_MAPPINGS` array for bulk listener registration avoids listing every mapping individually in PlayerControlState — reduces duplication and keeps the two states in sync.
- Diagonal movement normalization (normalize the combined direction vector before applying speed) was a simple addition that prevents the classic "strafe-running is faster" bug.

### What didn't work / surprised me

- jME's `MouseAxisTrigger` requires separate positive/negative mappings per axis (e.g., `LookLeft` vs `LookRight`), unlike key triggers which have a single mapping with press/release. This means 4 mouse mappings instead of 2, but it keeps the AnalogListener dispatch simple.
- Pitch clamping needs to track cumulative angle separately rather than deriving it from the camera direction, because extracting pitch from a Quaternion is error-prone and can drift.

### For future reference

- When building custom camera controllers in jME, always use `cam.lookAtDirection(dir, up)` rather than setting direction/up separately — it ensures the camera's internal Quaternion stays consistent.
- For yaw rotation, always rotate around world `UNIT_Y` (not the camera's up vector) to prevent roll accumulation.
- The `EYE_HEIGHT` constant (1.7f) will need to be coordinated with any future character/physics system — extract to a shared constants class if multiple systems need it.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (AppState pattern, input/control split, FPS camera approach, registration order — ADR-002)
