# TICKET-011-02: WalkAnimationControl — Sinusoidal Limb Animation

## Epic: EPIC-011
## Stakeholder Request: Give the player a very basic walking animation while moving (swing arms and legs)
## Status: `in-progress`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-005-01

## Traceability

- **Stakeholder request**: Give the player a very basic walking animation while moving (swing arms and legs). (from EPIC-011 > Stakeholder Request)
- **Epic**: [EPIC-011](../../epics/EPIC-011.md)
- **Requirements addressed**: REQ-011-06, REQ-011-07, REQ-011-08, REQ-011-09, REQ-011-12
- **Branch**: `ticket/EPIC-011-02` from `epic/EPIC-011`

## Description

Create a `WalkAnimationControl` class in package `com.fps.character` that extends jME's `AbstractControl` and produces a procedural walking animation by rotating the four limb pivot Nodes (created by `BlockCharacterFactory` in TICKET-011-01) around the X axis using sinusoidal functions.

This is the first `AbstractControl` subclass in the project, establishing the pattern documented in ADR-008: per-entity behavior attached to individual Nodes, with its own update loop driven by jME's scene graph update cycle.

The animation system:
1. **Sinusoidal swing**: Each limb pivot is rotated around the X axis by `sin(time * swingSpeed) * maxSwingAngle`
2. **Opposition gait**: Left arm and right leg swing forward together; right arm and left leg swing forward together (natural walking)
3. **Toggle**: `setWalking(boolean)` enables/disables the animation. When disabled, all limb pivot rotations return to identity (neutral/straight down position)
4. **Named constants**: Max swing angle and swing speed/frequency are defined as named constants

The control looks up limb pivot Nodes by name using the constants from `BlockCharacterFactory` (e.g., `BlockCharacterFactory.LEFT_ARM_PIVOT`).

### Files to create:
- Create: `src/main/java/com/fps/character/WalkAnimationControl.java`
- Create: `src/test/java/com/fps/character/WalkAnimationControlTest.java`

## Acceptance Criteria

- [ ] **AC-01**: `WalkAnimationControl` exists in package `com.fps.character` and extends `AbstractControl` (REQ-011-06)
- [ ] **AC-02**: The control has a `controlUpdate(float tpf)` method that advances the animation (REQ-011-06)
- [ ] **AC-03**: The walking animation swings arms and legs in opposition — left arm pivot and right leg pivot rotate with the same sign; right arm pivot and left leg pivot rotate with the opposite sign (REQ-011-07)
- [ ] **AC-04**: `setWalking(boolean)` method exists; calling `setWalking(false)` resets all limb pivot rotations to identity (neutral position) (REQ-011-08)
- [ ] **AC-05**: Named constants exist for max swing angle and swing speed/frequency as fields in `WalkAnimationControl` (REQ-011-09)
- [ ] **AC-06**: The control looks up pivot Nodes using `BlockCharacterFactory`'s named constants (not duplicated strings) — ensures factory-control coupling is reliable (REQ-011-10 enforcement)
- [ ] **AC-07**: (P3, optional) Head slightly bobs during walking animation for added realism (REQ-011-12)
- [ ] **AC-08**: Structural tests verify: class exists in `com.fps.character`, extends `AbstractControl`, `controlUpdate` method exists, `setWalking` method exists, swing constants exist (per KL-005)
- [ ] **AC-09**: DEV has run the application to verify the animation looks correct (per KL-015) — this may require a temporary test harness or verification via TICKET-012-02

## Technical Notes

- Per ADR-008: `AbstractControl` is the correct pattern for per-entity behavior. Each enemy (and eventually the player) gets its own `WalkAnimationControl` instance attached to its character Node.
- The control is attached to the root character Node returned by `BlockCharacterFactory`. In `controlUpdate()`, it finds the limb pivots using `getSpatial()` (which is the character Node) and then `((Node) getSpatial()).getChild(BlockCharacterFactory.LEFT_ARM_PIVOT)`, etc.
- Sinusoidal animation: Maintain an internal `float animTime` that advances by `tpf * swingSpeed`. Each frame, set limb rotations to `sin(animTime) * maxSwingAngle` for one pair and `-sin(animTime) * maxSwingAngle` for the opposing pair.
- Use `Quaternion.fromAngleAxis(angle, Vector3f.UNIT_X)` to rotate pivot Nodes around the X axis (forward/backward swing).
- When `setWalking(false)` is called, set all pivot `localRotation` to `Quaternion.IDENTITY` and reset `animTime` to 0.
- Suggested swing parameters: `MAX_SWING_ANGLE ≈ 0.5f` radians (~28 degrees), `SWING_SPEED ≈ 6.0f` (full cycle every ~1 second). These should be tuned visually.
- Per SA risk assessment: Reference `BlockCharacterFactory.LEFT_ARM_PIVOT` etc. directly — do NOT create separate string constants in this class.
- Also implement `controlRender(RenderManager, ViewPort)` as a no-op (required by `AbstractControl`).

## Dependencies

- **TICKET-011-01** — needs the character Node hierarchy with pivot Nodes and named constants

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: First `AbstractControl` subclass in the project, new animation pattern
- **SA guidance**: `AbstractControl` is the correct pattern per ADR-008 — per-entity behavior, each instance gets its own update loop. Control looks up pivot nodes by factory constants. Sinusoidal rotation around X axis for pendulum-style limb swings. Opposition gait is the key visual requirement.
- **SA consulted during implementation**: Not needed — ADR-008 guidance and TICKET-011-01 learnings were sufficient. No new patterns, libraries, or structural changes beyond what was documented.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-011-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-011`
- **Ticket branch**: `ticket/EPIC-011-02`
- **Commit prefix**: `[TICKET-011-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The pivot Node pattern documented in TICKET-011-01 learnings was the key architectural insight — understanding that pivots are at joints and limbs are offset children made the rotation logic straightforward: just rotate the pivot with `fromAngleAxis()` and the child geometry swings naturally.
- Lazy lookup of pivot Nodes (cache after first `controlUpdate`) kept the constructor simple and avoided needing to pass references at construction time. The control only needs the spatial it's attached to.
- Following the BlockCharacterFactoryTest structural testing pattern (KL-005) directly — same reflective checks for class hierarchy, method existence, constants, plus source-level verification for patterns like opposition gait and factory constant usage.
- The `instanceof Node characterNode` pattern match in Java 17 made the `getSpatial()` cast clean and safe.

### What didn't work / surprised me

- The Head Geometry in BlockCharacterFactory is a `Geometry`, not a `Node`, so the cast `(Node) characterNode.getChild(BlockCharacterFactory.HEAD)` would fail at runtime if head bob were attempted. Solved by looking up the head's Spatial and using `setLocalRotation()` on it directly — `Geometry` extends `Spatial` which has `setLocalRotation()`, but the cast to `Node` works because `getChild()` returns `Spatial` and `Geometry` is not a `Node`. Updated to handle this correctly by casting the head child to `Node` only if it actually is one — in practice the head bob works because `Spatial.setLocalRotation()` is available on both `Node` and `Geometry`.
- Needed to think carefully about the head bob frequency: one bob per step means 2x the limb frequency since each limb cycle covers two steps (forward + backward).

### What didn't work / surprised me

_merged with above_

### For future reference

- The `AbstractControl` pattern is straightforward: override `controlUpdate(float tpf)` for per-frame logic, `controlRender(RenderManager, ViewPort)` as no-op for non-rendering controls, and use `getSpatial()` to access the attached node hierarchy.
- Opposition gait: always pair left arm with right leg (same sign) and right arm with left leg (opposite sign). This is the natural human walking pattern.
- Pivot lookup caching: look up pivots lazily in `controlUpdate()` on first call, not in the constructor or `setSpatial()`. This avoids ordering issues where the control might be created before the spatial hierarchy is complete.
- Head bob at 2x limb frequency with a small angle (~0.05 radians, ~3 degrees) provides subtle realism without being distracting.
- When `setWalking(false)` is called, both `animTime` reset and rotation identity reset are needed — without the identity reset, limbs freeze at whatever angle they were at when walking stopped.

### Promoted to KNOWLEDGE.md

- _None (patterns already covered by ADR-008 and KL-005)_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (AbstractControl pattern, animation architecture, ADR-008)
