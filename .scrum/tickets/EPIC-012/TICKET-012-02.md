# TICKET-012-02: EnemyState AppState — Enemy Lifecycle, Spawning, and Main.java Registration

## Epic: EPIC-012
## Stakeholder Request: Spawn one enemy in close proximity that walks in a circle to demonstrate movement
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-005-02

## Traceability

- **Stakeholder request**: Spawn one enemy in close proximity that walks in a circle to demonstrate movement. No player-enemy interaction yet. (from EPIC-012 > Stakeholder Request)
- **Epic**: [EPIC-012](../../epics/EPIC-012.md)
- **Requirements addressed**: REQ-012-01, REQ-012-02, REQ-012-03, REQ-012-08, REQ-012-11, REQ-012-12, REQ-012-13
- **Branch**: `ticket/EPIC-012-02` from `epic/EPIC-012`

## Description

Create an `EnemyState` AppState in package `com.fps.enemy` that manages the enemy lifecycle: spawning a single block character enemy at a fixed map position, attaching patrol and animation controls, and cleaning up on removal.

This is the integration ticket that ties together all three preceding tickets:
1. Uses `BlockCharacterFactory.createBlockCharacter(assetManager)` (TICKET-011-01) to create the enemy model
2. Attaches `WalkAnimationControl` (TICKET-011-02) and enables walking animation
3. Attaches `CirclePatrolControl` (TICKET-012-01) to drive circular patrol movement
4. Registers `EnemyState` in `Main.simpleInitApp()` after `WeaponState` and before `HudState`

The enemy spawns at a fixed position approximately 10-15 units from map center in an open area, ensuring it is visible from the player's default spawn point. The spawn position must be far enough from walls that the patrol circle (radius ~5 units) does not intersect map geometry.

The patrol circle center is at the enemy's spawn position (P2, REQ-012-13).

### Files to create/modify:
- Create: `src/main/java/com/fps/enemy/EnemyState.java`
- Create: `src/test/java/com/fps/enemy/EnemyStateTest.java`
- Modify: `src/main/java/com/fps/core/Main.java` (add EnemyState registration)

## Acceptance Criteria

- [ ] **AC-01**: `EnemyState` exists in package `com.fps.enemy` and extends `BaseAppState` (REQ-012-01)
- [ ] **AC-02**: `EnemyState.initialize()` calls `BlockCharacterFactory.createBlockCharacter(assetManager)` and attaches the resulting Node to `rootNode` (REQ-012-02)
- [ ] **AC-03**: The enemy spawns at a fixed position (named constant) within the playable map area (±30 units per axis), approximately 10-15 units from center, in an open area visible from player spawn (REQ-012-03)
- [ ] **AC-04**: The spawn position is at least `PATROL_RADIUS + 1` units from any wall to prevent the patrol circle from intersecting map geometry (SA risk advisory)
- [ ] **AC-05**: `WalkAnimationControl` is attached to the enemy character Node with `setWalking(true)` called so the limb animation plays continuously (REQ-012-08)
- [ ] **AC-06**: `CirclePatrolControl` is attached to the enemy character Node with the patrol center at the spawn position (REQ-012-13, P2)
- [ ] **AC-07**: In `Main.java`, `EnemyState` registration appears after `WeaponState` and before `HudState` (REQ-012-11). Registration order: BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → **EnemyState** → HudState → DebugState
- [ ] **AC-08**: `EnemyState.cleanup()` detaches the enemy Node from `rootNode` and removes all controls from the enemy Node (REQ-012-12)
- [ ] **AC-09**: The enemy has NO physics controls — no `BetterCharacterControl`, no `RigidBodyControl` (REQ-012-10)
- [ ] **AC-10**: Structural tests verify: `EnemyState` extends `BaseAppState`, is in `com.fps.enemy`, has `initialize` and `cleanup` methods, spawn position constant exists, Main.java references EnemyState (per KL-005)
- [ ] **AC-11**: DEV has run the application to verify: enemy is visible from player spawn, enemy walks in a circle, arms and legs swing, enemy faces direction of travel, player can walk through enemy (per KL-015)

## Technical Notes

- Follow the `BaseAppState` pattern (KL-010) with symmetric `initialize()`/`cleanup()`.
- The registration order in `Main.java` places `EnemyState` after `WeaponState` and before `HudState`. The new line: `stateManager.attach(new EnemyState());` between `WeaponState` and `HudState`.
- Update the comment in `Main.java` to reflect the new registration order including `EnemyState`.
- Spawn position suggestion: approximately `(10, 0, 10)` or similar — in the open area of the map, visible when the player looks around from spawn. The Y coordinate should be at ground level (0 for a flat map). Check `MapState` for ground plane elevation.
- The spawn position must clear walls: if the map is 60×60 centered at origin (±30), and patrol radius is ~5, spawn should be at least 6 units from any edge.
- No physics cleanup needed (contrast with KL-019) since the enemy has no physics body. Cleanup is: remove controls from Node, detach Node from parent.
- Per SA (ADR-008): This is the integration AppState. It creates entities and attaches Controls, but does not contain per-entity behavior (that's in the Controls).
- Import `com.fps.character.BlockCharacterFactory` and `com.fps.character.WalkAnimationControl`.

## Dependencies

- **TICKET-011-01** — needs `BlockCharacterFactory.createBlockCharacter()`
- **TICKET-011-02** — needs `WalkAnimationControl` class
- **TICKET-012-01** — needs `CirclePatrolControl` class

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New AppState (`EnemyState`), integration of new packages (`com.fps.character`, `com.fps.enemy`), `Main.java` modification
- **SA guidance**: `BaseAppState` in `com.fps.enemy` (KL-010). AppState creates entity and attaches Controls — does not contain per-entity logic (ADR-008). Registration after WeaponState, before HudState — confirmed correct. No physics cleanup needed since no physics body. Spawn position must clear patrol radius from walls.
- **SA consulted during implementation**: Not needed — no new libraries, patterns, or structural changes beyond what was already approved in ADR-008. Implementation followed all SA guidance from refinement.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-012-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-012`
- **Ticket branch**: `ticket/EPIC-012-02`
- **Commit prefix**: `[TICKET-012-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The integration was straightforward because the three dependency tickets (TICKET-011-01, TICKET-011-02, TICKET-012-01) had clean, well-documented APIs. BlockCharacterFactory returns a Node, WalkAnimationControl has a simple `setWalking(true)` toggle, and CirclePatrolControl accepts a center Vector3f. The integration code in EnemyState is only ~20 lines of meaningful logic.
- The BaseAppState pattern (KL-010) with symmetric `initialize()`/`cleanup()` made the lifecycle management predictable. The cleanup pattern (remove all controls, detach from parent) was simple because there's no physics body to clean up (contrast with KL-019).
- Accessing rootNode via `app.getViewPort().getScenes().get(0)` works cleanly — this is the standard jME pattern for AppStates that need to attach to the scene graph.

### What didn't work / surprised me

- Structural tests that check source for the absence of class names (e.g., `assertFalse(content.contains("BetterCharacterControl"))`) can fail on Javadoc comments that mention those names for documentation purposes. The EnemyState Javadoc initially mentioned "BetterCharacterControl" and "RigidBodyControl" to explain that the enemy has no physics body, which caused two test failures. Fixed by rephrasing the Javadoc to say "no physics controls" without naming the specific classes.

### For future reference

- When writing "does not contain" structural tests on source files, be aware that Javadoc comments are part of the source text. Either (a) avoid mentioning forbidden class names in documentation, or (b) make the test smarter (e.g., check only non-comment lines, or check for import statements specifically). Option (a) is simpler and was used here.
- The `app.getViewPort().getScenes().get(0)` cast to Node is the standard way to get rootNode in a BaseAppState that doesn't have direct access to `rootNode`. This is safe because SimpleApplication always adds rootNode as the first scene in the default viewport.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (EnemyState architecture, registration order, cleanup pattern, ADR-008)
