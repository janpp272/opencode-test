# EPIC-013: Hostile NPC — Pathfinding, Chase AI, Contact Damage & Player Health

## Status: `done`

## Stakeholder Request

> Make the NPC hostile and attack the player. Need a health system for the player, pathfinding and collision detection for the NPC. The NPC should take the most efficient route directly to the player and 'attack'. Collision between NPC and player causes continuous damage. No player offense for now — the player can only run from the NPC. Proper pathfinding. NPC chases when player is within 5 units. At 0 HP: freeze game and display "You Died". Wire the existing HUD health display to real health.

## Epic Summary

Transform the NPC from a passive patrol entity into a hostile enemy that detects the player within a 5-unit range, pathfinds toward them using grid-based A*, and deals continuous contact damage on collision. A new player health system (100 HP) powers a "You Died" freeze state when depleted. The existing HUD health display is wired to the real health value. The player has no offensive capability — survival depends on outrunning the NPC (which moves at 0.9x player speed).

## Business Value

This is the first gameplay loop that creates tension and stakes: the player has something to fear. Health, damage, and hostile AI are foundational mechanics that every subsequent combat feature will build on. Pathfinding enables intelligent NPC behavior that scales to more complex maps and additional enemies.

## Requirements

### Must Have (P1)

- [ ] **REQ-013-01**: A `Pathfinder` interface exists in `com.fps.ai` with method `List<Vector3f> findPath(Vector3f start, Vector3f goal)` returning an ordered list of waypoints from start to goal, or an empty list if no path exists.
  - **Test**: Interface exists, has correct method signature, is in `com.fps.ai` package.

- [ ] **REQ-013-02**: A `Grid2D` class exists in `com.fps.ai` that represents a 2D navigation grid over the map's XZ plane. Cells are either walkable or blocked. Grid is built at initialization by inspecting the scene graph for physics-enabled geometry (obstacles).
  - **Test**: Class exists in `com.fps.ai`, has methods to query cell walkability, can be constructed from obstacle data.

- [ ] **REQ-013-03**: An `AStarPathfinder` class exists in `com.fps.ai` that implements `Pathfinder` using A* search on a `Grid2D`. Cell size is configurable with a default of 0.5 units. Returns the shortest obstacle-free path between two world positions.
  - **Test**: Class implements `Pathfinder`, accepts `Grid2D`, finds correct paths around known obstacles.

- [ ] **REQ-013-04**: The A* pathfinder correctly navigates the NPC around all obstacles in the current map, including through the building doorway (1.5 units wide). Obstacle cells include a buffer for the NPC's effective radius (~0.4 units).
  - **Test**: Pathfinder returns a valid path through the doorway and around walls/crates when tested with the current map layout.

- [ ] **REQ-013-05**: An `EnemyBehaviorControl` class exists in `com.fps.enemy` extending `AbstractControl`. It replaces `CirclePatrolControl` and contains a state enum with at least `PATROL` and `CHASE` states.
  - **Test**: Class exists, extends `AbstractControl`, has a state enum with PATROL and CHASE values.

- [ ] **REQ-013-06**: In `PATROL` state, the enemy walks in a circle (same behavior as the current `CirclePatrolControl` — center, radius, speed, facing direction of travel). This is the default state at spawn.
  - **Test**: Source contains circular patrol math (cos/sin positioning, -angle facing).

- [ ] **REQ-013-07**: In `CHASE` state, the enemy follows the A* path toward the player, moving at `ENEMY_SPEED` (0.9x player speed). The enemy faces the direction of travel along the path (toward the next waypoint).
  - **Test**: Source references pathfinder, uses waypoint following logic, applies facing rotation toward next waypoint.

- [ ] **REQ-013-08**: The NPC transitions from `PATROL` to `CHASE` when the player is within a detection range of 5 units. The detection range is a named constant `DETECTION_RANGE`.
  - **Test**: Constant exists with value 5.0f, source contains distance check logic.

- [ ] **REQ-013-09**: The NPC transitions from `CHASE` back to `PATROL` when the player moves beyond the detection range.
  - **Test**: Source contains logic to transition back to PATROL when distance exceeds range.

- [ ] **REQ-013-10**: The A* path is recomputed periodically during chase (not every frame). A named constant `PATH_RECOMPUTE_INTERVAL` controls the interval (default ~0.5–1.0 seconds).
  - **Test**: Constant exists, source contains a timer-based recomputation check.

- [ ] **REQ-013-11**: `EnemyBehaviorControl` receives the player Spatial and `Pathfinder` via constructor injection. No direct dependency on Application or AppStates from within the control.
  - **Test**: Constructor accepts Spatial and Pathfinder parameters, source does not import Application or AppState classes.

- [ ] **REQ-013-12**: `WalkAnimationControl` continues to work correctly on the enemy — arm/leg swings animate relative to the facing direction in both PATROL and CHASE states.
  - **Test**: Visual verification; `WalkAnimationControl` is still attached to the enemy Node.

- [ ] **REQ-013-13**: A `PlayerHealthState` class exists in `com.fps.player` extending `BaseAppState`. It owns the player's health value, initialized to 100.
  - **Test**: Class exists, extends BaseAppState, has `getHealth()` returning int, initial value is 100.

- [ ] **REQ-013-14**: `PlayerHealthState` performs a per-frame distance check between the player and each enemy. When distance is below `DAMAGE_RADIUS` (~1.2–1.5 units, named constant), continuous damage is applied: `health -= DAMAGE_PER_SECOND * tpf`.
  - **Test**: Constants `DAMAGE_RADIUS` and `DAMAGE_PER_SECOND` exist, source contains distance check and damage calculation.

- [ ] **REQ-013-15**: When health reaches 0, `PlayerHealthState` freezes the game: disables `PlayerControlState` (no movement), disables `EnemyState` (NPCs stop), and signals HUD to display "You Died".
  - **Test**: Source contains logic to disable sibling AppStates and set a death flag, `isAlive()` method exists.

- [ ] **REQ-013-16**: `HudState` displays the player's real health value (read from `PlayerHealthState.getHealth()`) instead of the hardcoded 100.
  - **Test**: Source references `PlayerHealthState`, no hardcoded health value in HUD display logic.

- [ ] **REQ-013-17**: `HudState` displays a "You Died" message prominently on screen when `PlayerHealthState.isAlive()` returns false.
  - **Test**: Source contains death message display logic conditioned on `isAlive()`.

- [ ] **REQ-013-18**: `PlayerHealthState` is registered in `Main.java` in the correct AppState initialization order (after `EnemyState`, before `HudState`).
  - **Test**: Source-level verification of registration order in Main.java.

- [ ] **REQ-013-19**: The NPC has no physics body — collision detection uses distance-based checks, not physics collision listeners or GhostControl. Movement remains scene-graph-only (`setLocalTranslation`).
  - **Test**: Source does not import BetterCharacterControl, GhostControl, or PhysicsCollisionListener in enemy classes.

- [ ] **REQ-013-20**: `EnemyState` constructs `EnemyBehaviorControl` with the player Spatial and a `Pathfinder` instance, replacing the current `CirclePatrolControl` construction.
  - **Test**: Source creates EnemyBehaviorControl (not CirclePatrolControl), passes player reference and pathfinder.

- [ ] **REQ-013-21**: The `Grid2D` navigation grid is built from runtime scene-graph inspection — it examines actual geometry positions, not hardcoded obstacle data.
  - **Test**: Source does not hardcode obstacle positions; uses scene-graph traversal or equivalent.

### Should Have (P2)

- [ ] **REQ-013-22**: Path smoothing removes unnecessary intermediate waypoints for more natural NPC movement (e.g., if three consecutive waypoints are collinear, the middle one is removed).
  - **Test**: Pathfinder output for a straight-line path contains only start and end waypoints.

- [ ] **REQ-013-23**: Detection range uses hysteresis — chase activates at 5 units but deactivates at a slightly larger range (e.g., 7 units) to prevent rapid state flickering at the boundary.
  - **Test**: A `DETECTION_LOSE_RANGE` constant exists and is larger than `DETECTION_RANGE`.

- [ ] **REQ-013-24**: `EnemyState.onDisable()` disables all controls on the enemy Node (stops animation and behavior) to support the death-freeze.
  - **Test**: Source iterates enemy Node controls and calls setEnabled(false) in onDisable().

- [ ] **REQ-013-25**: On death freeze, `PlayerControlState` stops all player physics movement (`setWalkDirection(ZERO)`) before being disabled, preventing physics drift.
  - **Test**: Source calls setWalkDirection(Vector3f.ZERO) or equivalent before disabling.

### Could Have (P3)

- [ ] **REQ-013-26**: A visual indicator (e.g., enemy color change from teal to red) when the NPC transitions from PATROL to CHASE state, giving the player a visual warning.
  - **Test**: Source modifies enemy material color on state transition.

- [ ] **REQ-013-27**: A `PathUtils` utility class in `com.fps.ai` for path smoothing and grid-to-world coordinate conversion.
  - **Test**: Class exists with static utility methods.

### Won't Have (this iteration)

- **Player offense**: No shooting, no damage to NPC — player can only run. Will be added in a future epic.
- **NPC health**: NPC is invulnerable. No health bar or damage model for enemies.
- **Multiple NPCs**: Single NPC only. Multi-enemy support may come later.
- **Respawn/restart**: No respawn after death. Game freezes permanently. Restart mechanics deferred.
- **Dynamic obstacles**: Grid is built once at initialization. Moving obstacles or destructible walls are not supported.
- **NavMesh/Recast**: Grid-based A* is sufficient for current map complexity. NavMesh migration deferred per SA recommendation.

## Scope Boundaries

### In Scope

- Grid-based A* pathfinding system (`com.fps.ai` package)
- NPC behavior control with PATROL/CHASE states (replaces `CirclePatrolControl`)
- Player health system (`PlayerHealthState` AppState)
- Distance-based NPC-player collision detection
- Continuous contact damage
- Death state (freeze + "You Died" HUD message)
- Wiring HUD health display to real health value
- Deletion of `CirclePatrolControl` (logic absorbed into `EnemyBehaviorControl`)

### Out of Scope

- Player offense (shooting NPCs, dealing damage to NPCs)
- NPC health, death, or respawn
- Multiple simultaneous NPCs
- Player respawn or game restart after death
- Sound effects for chase/damage/death
- NavMesh or Recast4j integration
- Dynamic obstacle updates to the navigation grid

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-011 | blocks this epic | Block character model (enemy visual) | resolved (done) |
| EPIC-012 | blocks this epic | Enemy AppState and patrol control (being replaced) | resolved (done) |
| EPIC-007 | blocks this epic | HUD system (health display to be wired up) | resolved (done) |
| EPIC-006 | blocks this epic | Player movement system (BetterCharacterControl, speed constants) | resolved (done) |

### External Dependencies

- None. Grid-based A* is implemented from scratch. No new libraries or dependencies.

## Open Questions

- None — all questions resolved during stakeholder Q&A and SA consultation.

## Notes

- **SA recommends ADR-009** covering pathfinding, NPC collision detection approach, health/damage architecture, and behavior states. SA will draft after SM creates tickets.
- **CirclePatrolControl deletion**: Logic is absorbed into `EnemyBehaviorControl`'s PATROL state. The `CirclePatrolControlTest` must be updated or replaced with `EnemyBehaviorControlTest`.
- **NPC model width**: ~0.8 units (BlockCharacterFactory body is 0.4 wide + arms). Player capsule radius is 0.4. `DAMAGE_RADIUS` of ~1.2–1.5 units should feel like "touching."
- **Path recomputation**: Not every frame — use a timer (0.5–1.0s interval) to avoid unnecessary A* calls, even though the grid is small (~14,400 cells).
- **Player reference injection**: `EnemyState` can get the player Spatial from `PlayerControlState` via `getState()` — registration order in Main.java guarantees `PlayerControlState` initializes first.
- **Death freeze**: Must also zero out player walk direction before disabling physics to prevent drift.
- **Grid building**: SA recommends runtime scene-graph inspection over hardcoded positions — examine Geometries with RigidBodyControl to find obstacles. Include NPC radius buffer when marking blocked cells.
- **SA ticket ordering suggestion**: Pathfinder → EnemyBehaviorControl → PlayerHealthState → HUD integration → Tuning.

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domains — pathfinding (AI), collision detection model change, health/damage system
- **SA assessment**: FEASIBLE. Recommends grid-based A* over NavMesh/Recast4j (right-sized for current map complexity, zero external dependencies, excellent testability). No physics body on NPC — distance-based collision detection instead (avoids conflicting with scene-graph-only movement model). Single `EnemyBehaviorControl` with state enum (not separate controls or formal state machine). Separate `PlayerHealthState` AppState (not inside PlayerControlState). ADR-009 recommended.
- **Resulting changes**: 
  - Added REQ-013-19 (no physics body on NPC — SA explicitly recommended against BetterCharacterControl/GhostControl)
  - Added REQ-013-21 (grid built from scene-graph inspection — SA recommended over hardcoded positions)
  - Added REQ-013-23 (hysteresis — SA suggested to prevent state flickering)
  - Added REQ-013-11 (constructor injection — SA recommended for testability)
  - Scoped pathfinding to grid-based A* specifically (SA ruled out NavMesh as overkill)

## PO Acceptance Record

- **Accepted / Rejected**: Accepted — 2026-02-23
- **If rejected**: _N/A_
- **Rejection cycle count**: 0
- **Verification notes**: All 21 P1 requirements verified in source. All 4 P2 and 2 P3 requirements also delivered. 22/22 automated checks passed: all 6 new classes exist in correct packages, CirclePatrolControl deleted, Pathfinder interface has correct method signature, EnemyBehaviorControl extends AbstractControl with PATROL/CHASE enum, detection/hysteresis constants correct (5.0f/7.0f), constructor injection confirmed (no AppState imports), PlayerHealthState has getHealth()/isAlive() with 100 HP initial, DAMAGE_RADIUS and DAMAGE_PER_SECOND constants present, death logic disables sibling AppStates, HudState has "You Died" message, Main.java registration order correct, no physics imports in enemy classes, Grid2D built from scene graph traversal. All 5 test files exist. `./gradlew check` BUILD SUCCESSFUL. v0.6.0 tagged, epic branch cleaned up.

## Learnings

### Requirements insights

- The 21 P1 + 4 P2 + 2 P3 requirement structure worked well for this complex epic. SA consultation before writing requirements was essential — it shaped 5 requirements (REQ-013-11, -19, -21, -23 and scoped pathfinding to grid A*) that wouldn't have existed otherwise.
- Requiring constructor injection (REQ-013-11) as a P1 requirement was valuable — it enforces testability at the requirements level, not just as a code review preference.

### Scoping insights

- The epic was well-sized at 21 story points across 4 tickets and 2 sprints. SA's suggested ticket ordering (pathfinder → behavior control → health → HUD) was correct and created clean dependency chains.
- Including the P3 requirements (color change on chase, PathUtils) was worth it — they were delivered without impacting the timeline and added meaningful gameplay feedback.

### Stakeholder communication

- The stakeholder's 6 answers to clarifying questions were clear and sufficient. The key decisions (proper pathfinding, 5-unit detection, continuous damage, freeze-on-death) all mapped cleanly to testable requirements.

### Promoted to KNOWLEDGE.md

- _None (no new broadly-applicable learnings beyond KL-027/KL-028 already promoted from CR-004)_

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (feasibility — pathfinding approach, NPC collision model, health architecture, behavior state pattern)
