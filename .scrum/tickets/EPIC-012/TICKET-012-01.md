# TICKET-012-01: CirclePatrolControl — Circular Patrol Movement

## Epic: EPIC-012
## Stakeholder Request: Spawn one enemy that walks in a circle to demonstrate movement
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-005-02

## Traceability

- **Stakeholder request**: Spawn one enemy in close proximity that walks in a circle to demonstrate movement. No player-enemy interaction yet. (from EPIC-012 > Stakeholder Request)
- **Epic**: [EPIC-012](../../epics/EPIC-012.md)
- **Requirements addressed**: REQ-012-04, REQ-012-05, REQ-012-06, REQ-012-07, REQ-012-09, REQ-012-10
- **Branch**: `ticket/EPIC-012-01` from `epic/EPIC-012`

## Description

Create a `CirclePatrolControl` class in package `com.fps.enemy` that extends jME's `AbstractControl` and moves the attached Spatial in a circular path using direct scene graph positioning (`setLocalTranslation`) — no physics.

The circular patrol uses:
1. **Angular velocity** computed from linear speed and radius: `angularSpeed = speed / radius`
2. **Position update** each frame: `x = center.x + radius * cos(angle)`, `z = center.z + radius * sin(angle)`; angle advances by `angularSpeed * tpf` each frame
3. **Facing direction**: The Spatial rotates around the Y axis to face tangent to the circle path (perpendicular to the radius vector)
4. **Enemy speed**: `0.9 * PlayerControlState.MOVE_SPEED` (~1.8 units/sec)
5. **Patrol radius**: Named constant, default ~5 units

This is the second `AbstractControl` in the project (after `WalkAnimationControl`), following the pattern documented in ADR-008.

**Important per ADR-008**: Because this uses direct `setLocalTranslation()` (not `BetterCharacterControl.setWalkDirection()`), tpf scaling IS correct here. This is the opposite of KL-018 which prohibits tpf with `setWalkDirection()`. The enemy has no physics body — movement is purely scene graph based.

### Files to create:
- Create: `src/main/java/com/fps/enemy/CirclePatrolControl.java`
- Create: `src/test/java/com/fps/enemy/CirclePatrolControlTest.java`

## Acceptance Criteria

- [ ] **AC-01**: `CirclePatrolControl` exists in package `com.fps.enemy` and extends `AbstractControl` (REQ-012-04)
- [ ] **AC-02**: The control has a `controlUpdate(float tpf)` method that advances the circular patrol (REQ-012-04)
- [ ] **AC-03**: The patrol control has fields for `radius`, `speed`, and `center`; position is computed as `center + (radius * cos(angle), y, radius * sin(angle))`; angle advances by `angularSpeed * tpf` each frame (REQ-012-05)
- [ ] **AC-04**: The enemy speed constant equals `PlayerControlState.MOVE_SPEED * 0.9f` (~1.8 units/sec) (REQ-012-06)
- [ ] **AC-05**: Each frame, the Spatial's local rotation is set to face the tangent direction of the circle (perpendicular to the radius); the enemy faces the direction of travel, not the circle center (REQ-012-07)
- [ ] **AC-06**: `PATROL_RADIUS` constant exists with a default of approximately 5 units (REQ-012-09)
- [ ] **AC-07**: No physics controls are added to the Spatial — movement is purely via `setLocalTranslation()` (REQ-012-10)
- [ ] **AC-08**: `controlRender(RenderManager, ViewPort)` is implemented as a no-op (required by `AbstractControl`)
- [ ] **AC-09**: Structural tests verify: class exists in `com.fps.enemy`, extends `AbstractControl`, `controlUpdate` method exists, speed and radius constants exist, speed references `PlayerControlState.MOVE_SPEED` (per KL-005)

## Technical Notes

- Per ADR-008: Use direct `setLocalTranslation()` for positioning. No `BetterCharacterControl`, no `RigidBodyControl`.
- tpf usage: `angle += angularSpeed * tpf` is correct here. Contrast with KL-018 which prohibits tpf with `setWalkDirection()` — that rule applies to physics-based movement only. See ADR-008 guideline table.
- Facing direction: The tangent to a circle at angle θ points in the direction θ + π/2. Use `Quaternion.fromAngleAxis()` around `Vector3f.UNIT_Y` to set the rotation.
- The constructor should accept `center` (Vector3f), `radius` (float), and `speed` (float) parameters, with sensible defaults available as constants.
- Enemy speed derivation: `ENEMY_SPEED = PlayerControlState.MOVE_SPEED * 0.9f`. Reference the constant directly — do not hardcode 1.8f.
- The control does NOT reference the character model's internal hierarchy — it only calls `getSpatial().setLocalTranslation()` and `getSpatial().setLocalRotation()`. It works on any Spatial.

## Dependencies

- None — this control is independent of the character model (EPIC-011). It operates on any Spatial via `getSpatial()`.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Second `AbstractControl` in project, new movement pattern (scene-graph-only), new package (`com.fps.enemy`)
- **SA guidance**: Independent of character model — correct. Uses `getSpatial()` for positioning, no knowledge of model hierarchy. Angular velocity from `speed/radius` is physically correct. tpf is correct for direct positioning (contrast with KL-018). ADR-008 documents the scene-graph vs. physics decision.
- **SA consulted during implementation**: Not needed — ADR-008 guidance and TICKET-011-02 learnings were sufficient. No new patterns, libraries, or structural changes beyond what was documented. The control follows the same AbstractControl pattern as WalkAnimationControl.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-012-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-012`
- **Ticket branch**: `ticket/EPIC-012-01`
- **Commit prefix**: `[TICKET-012-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The AbstractControl pattern from TICKET-011-02 (WalkAnimationControl) transferred directly — same structure: override `controlUpdate(float tpf)`, `controlRender` as no-op, use `getSpatial()` to manipulate the attached spatial. The second AbstractControl was significantly faster to implement than the first.
- Deriving `ENEMY_SPEED` from `PlayerControlState.MOVE_SPEED * 0.9f` rather than hardcoding ensures the enemy speed stays proportional if the player speed is ever tuned. The test verifies this derivation both at the value level and at the source level.
- The structural test pattern from WalkAnimationControlTest (KL-005) was directly reusable — same assertPublicStaticFinalFloat helper, same source-level verification approach. Added tests for constructor overloads and negative assertions (no physics classes referenced in source).
- Constructor overloading with sensible defaults (full params, center-only, no-arg) keeps the API flexible for EnemyState while maintaining testability.

### What didn't work / surprised me

- Source-level test `sourceDoesNotUseBetterCharacterControl` initially failed because the Javadoc in CirclePatrolControl.java referenced `BetterCharacterControl` by name in a contrast explanation. Fixed by rewording to "physics character control's `setWalkDirection()`". Lesson: source-level tests scan the entire file including comments — Javadoc content matters for these assertions.

### For future reference

- When writing source-level "does not use X" tests, be aware that Javadoc references to the prohibited class/pattern will trigger false positives. Either word Javadoc carefully to avoid the exact string, or scope the source-level test to exclude comment blocks (more complex).
- The angular speed formula `speed / radius` ensures constant linear speed regardless of patrol radius. If future enemies have different radii, they'll all move at the same linear speed as long as they share the same `speed` parameter.
- The tangent direction `angle + PI/2` produces correct facing for counterclockwise patrol. For clockwise patrol, use `angle - PI/2`. The current implementation always patrols counterclockwise.
- The center vector is cloned in the constructor to prevent external mutation from affecting the patrol path — defensive copying is important for mutable jME types like Vector3f.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (AbstractControl pattern, scene-graph movement, tpf guidelines, ADR-008)
