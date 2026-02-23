# TICKET-013-02: EnemyBehaviorControl with PATROL/CHASE States

## Epic: EPIC-013
## Stakeholder Request: Make the NPC hostile. NPC chases when player is within 5 units. NPC should take the most efficient route directly to the player.
## Status: `review`
## Story Points: 8
## Assigned To: DEV
## Sprint: SPRINT-006-01

## Traceability

- **Stakeholder request**: "Make the NPC hostile and attack the player. NPC chases when player is within 5 units. The NPC should take the most efficient route directly to the player."
- **Epic**: [EPIC-013](../../epics/EPIC-013.md)
- **Requirements addressed**: REQ-013-05, REQ-013-06, REQ-013-07, REQ-013-08, REQ-013-09, REQ-013-10, REQ-013-11, REQ-013-12, REQ-013-19, REQ-013-20, REQ-013-23 (P2), REQ-013-26 (P3)
- **Branch**: `ticket/EPIC-013-02` from `epic/EPIC-013`

## Description

Create `EnemyBehaviorControl` in `com.fps.enemy` to replace `CirclePatrolControl`. This is a single `AbstractControl` subclass with an internal state enum (`PATROL`, `CHASE`) that manages the enemy's movement behavior.

**PATROL state** (default at spawn): Same circular patrol behavior as the current `CirclePatrolControl` — angular velocity, `setLocalTranslation()`, face tangent direction (KL-027: jME default forward is +Z, use `-angle` for facing). This absorbs all of `CirclePatrolControl`'s logic.

**CHASE state**: When the player is within `DETECTION_RANGE` (5 units), the enemy transitions to CHASE. In this state, the enemy follows A* path waypoints toward the player at `ENEMY_SPEED` (0.9x player speed). The enemy faces the direction of travel along the path. Path is recomputed on a timer (`PATH_RECOMPUTE_INTERVAL`, 0.5-1.0s), not every frame.

**State transitions**:
- PATROL → CHASE: player distance < `DETECTION_RANGE` (5 units)
- CHASE → PATROL: player distance > `DETECTION_RANGE` (or `DETECTION_LOSE_RANGE` = 7 units with hysteresis, P2)

**Constructor injection** (REQ-013-11, ADR-009 Decision 4): `EnemyBehaviorControl(Spatial playerSpatial, Pathfinder pathfinder, Vector3f patrolCenter)`. No `Application` or `AppState` dependency — fully testable.

**Deletions**: `CirclePatrolControl.java` is deleted (logic absorbed). `CirclePatrolControlTest.java` is replaced with `EnemyBehaviorControlTest.java`.

**EnemyState modifications** (REQ-013-20): `EnemyState.initialize()` constructs `Grid2D` from the scene graph, constructs `AStarPathfinder`, and constructs `EnemyBehaviorControl` (replacing `CirclePatrolControl` construction). `EnemyState` gets the player Spatial from `PlayerControlState` via `getState()`. `EnemyState.onDisable()` is implemented (REQ-013-24, P2) to disable all controls on the enemy Node for death-freeze support.

**WalkAnimationControl** (REQ-013-12): Continues working unmodified — `setWalking(true)` is called by `EnemyBehaviorControl` in both states.

**Visual indicator** (REQ-013-26, P3): Enemy color changes from teal to red on PATROL→CHASE transition.

## Acceptance Criteria

- [ ] **AC-01**: `EnemyBehaviorControl` class exists in `com.fps.enemy`, extends `AbstractControl`, and has an internal state enum with `PATROL` and `CHASE` values.
- [ ] **AC-02**: In PATROL state, source contains circular patrol math (cos/sin positioning, `-angle` facing per KL-027). This is the default state at spawn.
- [ ] **AC-03**: In CHASE state, source references `Pathfinder`, uses waypoint-following logic, and applies facing rotation toward the next waypoint.
- [ ] **AC-04**: `DETECTION_RANGE` named constant exists with value `5.0f`. Source contains distance check logic for PATROL→CHASE transition.
- [ ] **AC-05**: Source contains logic to transition from CHASE back to PATROL when player distance exceeds the detection range.
- [ ] **AC-06**: `PATH_RECOMPUTE_INTERVAL` named constant exists. Source contains timer-based recomputation check (path is NOT recomputed every frame).
- [ ] **AC-07**: Constructor accepts `Spatial playerSpatial`, `Pathfinder pathfinder`, and `Vector3f patrolCenter` parameters. Source does NOT import `Application`, `BaseAppState`, or `AppState` classes.
- [ ] **AC-08**: `WalkAnimationControl` is still attached to the enemy Node and functions in both states. `EnemyBehaviorControl` calls `setWalking()` appropriately.
- [ ] **AC-09**: `CirclePatrolControl.java` is deleted. `CirclePatrolControlTest.java` is deleted or replaced with `EnemyBehaviorControlTest.java`.
- [ ] **AC-10**: `EnemyState` constructs `EnemyBehaviorControl` (not `CirclePatrolControl`), passes player Spatial and `Pathfinder` instance.
- [ ] **AC-11**: `EnemyState` constructs `Grid2D` from the scene graph and `AStarPathfinder` during initialization.
- [ ] **AC-12**: Source does NOT import `BetterCharacterControl`, `GhostControl`, or `PhysicsCollisionListener` in enemy classes. Movement remains `setLocalTranslation()` only.
- [ ] **AC-13**: `ENEMY_SPEED` constant exists (value = `PlayerControlState.MOVE_SPEED * 0.9f`).
- [ ] **AC-14**: (P2) `DETECTION_LOSE_RANGE` constant exists and is larger than `DETECTION_RANGE` (hysteresis to prevent state flickering).
- [ ] **AC-15**: (P2) `EnemyState.onDisable()` iterates enemy Node controls and calls `setEnabled(false)` on each.
- [ ] **AC-16**: (P3) Source modifies enemy material color on state transition (visual chase indicator).
- [ ] **AC-17**: All tests pass with `./gradlew check`. No regressions in existing tests (other than expected CirclePatrolControlTest deletion).
- [ ] **AC-18**: Application launches successfully with `./run.sh`. Enemy patrols in circle. When player approaches within 5 units, enemy chases using A* pathfinding. When player moves away, enemy returns to patrol.

## Technical Notes

- ADR-009 Decision 4 governs the behavior control architecture. ADR-009 Decision 1 governs pathfinding integration.
- ADR-008 established `AbstractControl` for per-entity behavior. `EnemyBehaviorControl` follows this pattern.
- KL-027: jME default forward is +Z. Use `-angle` for patrol facing, face toward next waypoint for chase.
- KL-028: Scene graph composes parent+child rotations — WalkAnimationControl limb swings work automatically with parent rotation changes.
- KL-026: Source-level absence tests may match Javadoc — avoid naming forbidden classes in documentation.
- `EnemyState` must get the player Spatial. The player Spatial is accessible from `PlayerControlState` — `EnemyState` can use `getState(PlayerControlState.class)` to get the player reference. Note: there should be a method on PlayerControlState to get the player spatial, or EnemyState can access the rootNode and find it.
- When transitioning from CHASE back to PATROL, the patrol angle should be reset based on the current position relative to patrol center to avoid position jumps.

## Dependencies

- **TICKET-013-01**: Requires `Pathfinder` interface, `Grid2D`, and `AStarPathfinder` from `com.fps.ai`.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Replacing existing control, new behavior pattern, cross-package dependency (enemy→ai)
- **SA guidance**: ADR-009 Decision 4 — Single `EnemyBehaviorControl` with PATROL/CHASE enum states. Constructor injection for testability. Absorb CirclePatrolControl logic. Path recomputation on timer. Hysteresis for detection range (P2).
- **SA consulted during implementation**: No — implementation followed ADR-009 guidance without introducing new libraries, patterns, or structural changes

## Definition of Done

This is the **single source of truth** for ticket completion. A ticket is done when:

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-013-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: All code branches are in the `game/` submodule (see [BRANCHING.md](../../BRANCHING.md))
- **Epic branch**: `epic/EPIC-013`
- **Ticket branch**: `ticket/EPIC-013-02`
- **Commit prefix**: `[TICKET-013-02]` (see [BRANCHING.md](../../BRANCHING.md) for conventions)

## Re-estimation

- **Original estimate**: 8 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Constructor injection pattern (ADR-009 Decision 4) kept `EnemyBehaviorControl` fully decoupled from the app-state system — no Application/BaseAppState imports needed, clean testability
- Absorbing `CirclePatrolControl` patrol math directly into `EnemyBehaviorControl.updatePatrol()` preserved the proven cos/sin + `-angle` facing pattern (KL-027) with zero behavioral regression
- The `Pathfinder` interface abstraction made it trivial to wire `AStarPathfinder` through `EnemyState` without `EnemyBehaviorControl` knowing the concrete implementation
- Hysteresis (5/7 unit detection/lose ranges) was straightforward to implement and eliminates state flickering at boundary distances

### What didn't work / surprised me

- `EnemyState` needs the player spatial from `PlayerControlState` — `PlayerControlState` didn't have a public getter, requiring the addition of `getPlayerNode()`. Cross-state data access should be planned in the ticket's technical notes when inter-state dependencies exist
- The `Grid2D` constructor takes the scene root `Node`, which in jME is obtained via `app.getViewPort().getScenes().get(0)` — not immediately obvious, worth documenting

### For future reference

- When transitioning CHASE→PATROL, resetting the patrol angle via `atan2(dz, dx)` relative to patrol center prevents position jumps — essential for smooth state transitions in circular-path behavior
- `BlockCharacterFactory` names the body geometry "Body" — use `enemyNode.getChild("Body")` to access it for material color changes
- The path recompute timer (`PATH_RECOMPUTE_INTERVAL = 0.5s`) strikes a good balance between responsiveness and computational cost — too short causes unnecessary A* calls, too long causes stale paths
- `WalkAnimationControl.setWalking(true)` is called every frame in `controlUpdate()` rather than only on state transitions — simpler and safe since it's a lightweight setter

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-009 — enemy behavior states, CirclePatrolControl replacement, constructor injection)
