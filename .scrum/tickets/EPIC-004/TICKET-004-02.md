# TICKET-004-02: Physics-Based Player Movement with BetterCharacterControl

## Epic: EPIC-004
## Stakeholder Request: The player needs physics-based movement with gravity, collision, and jumping on a map with real obstacles
## Status: `backlog`
## Story Points: 5
## Assigned To: unassigned
## Sprint: SPRINT-004

## Traceability

- **Stakeholder request**: Physics-based movement with gravity, collision, jumping, and real obstacles (from EPIC-004 > Stakeholder Request)
- **Epic**: [EPIC-004](../../epics/EPIC-004.md)
- **Requirements addressed**: REQ-004-02, REQ-004-03, REQ-004-04, REQ-004-06, REQ-004-07, REQ-004-08, REQ-004-09, REQ-004-10
- **Branch**: `ticket/EPIC-004-02` from `epic/EPIC-004`

## Description

Refactor `PlayerControlState` from camera-only movement to physics-driven movement using `BetterCharacterControl`. This is the core physics movement ticket — it replaces the current direct camera manipulation with a player `Node` that has a `BetterCharacterControl` attached, providing gravity, ground collision, and WASD movement via `setWalkDirection()`. The camera follows the player node at eye height.

This ticket addresses the tightly-coupled set of behaviors that are not independently testable (per KL-003): creating the player node, attaching the character control, computing walk direction from camera facing, making the camera follow the node, gravity, ground collision, and WASD movement are all one observable behavior — "the player walks on solid ground."

Key changes to `PlayerControlState`:
- Create a player `Node` with `BetterCharacterControl` (capsule collision shape via constructor params)
- Replace direct `cam.setLocation()` movement with `characterControl.setWalkDirection()`
- WASD movement direction computed relative to camera facing (camera yaw determines forward/strafe directions)
- Camera position tracks player node world translation + eye height offset
- Mouse look (yaw/pitch) continues to work — pitch still clamped to prevent over-rotation
- `MOVE_SPEED` should move from `PlayerInputState` to `PlayerControlState` alongside the new physics constants (SA note)
- Physics parameters defined as named constants: gravity strength, capsule radius, capsule height, mass, eye height offset, move speed
- `SPAWN_POINT` constant for initial player position
- `ShootingState` must remain completely unchanged (REQ-004-07) — it follows the camera, which now follows the player node. This validates the KL-010 AppState decoupling.

The existing `WorldState` ground plane serves as the test surface for verifying gravity and ground collision. A test wall should be added to WorldState temporarily (or verified against the ground plane edge) to confirm collision detection works.

## Acceptance Criteria

- [ ] **AC-01**: `PlayerControlState` creates a player `Node` with `BetterCharacterControl` attached; the node is added to the scene graph and the control is added to the physics space
- [ ] **AC-02**: The player falls from a slight height and lands on the ground plane (gravity works — REQ-004-03)
- [ ] **AC-03**: The player cannot walk through the ground (ground collision — REQ-004-04)
- [ ] **AC-04**: WASD movement works relative to the camera's facing direction: W=forward, S=backward, A=strafe left, D=strafe right (REQ-004-08)
- [ ] **AC-05**: The camera position tracks the player node's world translation plus an eye-height offset; mouse look (yaw/pitch) continues to work (REQ-004-06)
- [ ] **AC-06**: `ShootingState.java` has zero code changes — left-click still produces muzzle flash and gunshot sound (REQ-004-07)
- [ ] **AC-07**: Physics parameters are defined as named constants: gravity strength, capsule radius, capsule height, mass, eye height offset, move speed (REQ-004-10)
- [ ] **AC-08**: A `SPAWN_POINT` constant exists; changing it changes where the player appears on launch (REQ-004-09)
- [ ] **AC-09**: Structural tests verify: player Node creation, BetterCharacterControl attachment, named constants existence, class structure
- [ ] **AC-10**: DEV has run the application to verify physics movement works end-to-end — walking, gravity, collision, camera following, shooting all functional (per KL-015)

## Technical Notes

- `BetterCharacterControl` constructor takes `(float radius, float height, float mass)` — these define the capsule collision shape. SA recommends capsule ~0.8m wide × 1.8m tall relative to map scale.
- `BetterCharacterControl.setWalkDirection(Vector3f)` — the vector's magnitude is the speed. Compute from camera direction (flattened to XZ plane) × MOVE_SPEED.
- `BetterCharacterControl` handles gravity automatically when added to the physics space.
- Camera follow pattern: each frame in `update()`, set `cam.setLocation(playerNode.getWorldTranslation().add(0, eyeHeight, 0))`.
- `MOVE_SPEED` currently lives in `PlayerInputState` — migrate it to `PlayerControlState` with the other physics constants per SA guidance.
- The existing WorldState ground plane is sufficient as a collision test surface. No need to add new geometry — the ground plane already has edges the player could walk off.
- `ShootingState` follows the camera (via `cam.getDirection()`, `cam.getLocation()`). Since the camera now follows the player node, shooting should work without any changes to `ShootingState`. This is a key validation of KL-010 (AppState decoupling).

## Dependencies

- TICKET-004-01 (BulletAppState must be registered and physics space must exist)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Core movement paradigm change, BetterCharacterControl integration, cross-module impact (player + physics)
- **SA guidance**: Use BetterCharacterControl (not CharacterControl or raw RigidBodyControl). Capsule shape via constructor. setWalkDirection() for movement. Camera follows node. MOVE_SPEED should migrate to PlayerControlState. ShootingState must be unchanged. All physics params as named constants. See ADR-004 Decisions 2, 4, 6, 7.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-004-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-004`
- **Ticket branch**: `ticket/EPIC-004-02`
- **Commit prefix**: `[TICKET-004-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- _To be filled after implementation_

### What didn't work / surprised me

- _To be filled after implementation_

### For future reference

- _To be filled after implementation_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (BetterCharacterControl integration, physics movement architecture — ADR-004)
