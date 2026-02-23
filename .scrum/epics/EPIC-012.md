# EPIC-012: NPC Enemy with Patrol AI

## Status: `accepted`

## Stakeholder Request

> Spawn one enemy in close proximity that walks in a circle to demonstrate movement. No player-enemy interaction yet.

## Epic Summary

Create an NPC enemy system that spawns a block character (from EPIC-011's factory) at a fixed position on the map and patrols in a circle. The enemy uses direct scene graph positioning (no physics) since there is no player-enemy interaction. The enemy walks at 0.9× the player's base speed (~1.8 units/sec), always faces the direction of travel, and plays the walking animation from EPIC-011. A new `EnemyState` AppState in `com.fps.enemy` manages the enemy lifecycle, and a `CirclePatrolControl` drives the circular movement.

## Business Value

A visible, animated, moving enemy is the first step toward actual FPS gameplay. Even without combat, seeing an enemy walking around the map creates the feeling that the world is inhabited and sets the stage for future interaction (targeting, shooting, damage). The patrol AI demonstrates that the engine can handle NPC movement independently of the player, which is foundational for all future enemy behavior (pathfinding, aggro, combat AI).

## Requirements

### Must Have (P1)

- [x] **REQ-012-01**: `EnemyState` AppState in package `com.fps.enemy` extends `BaseAppState` and manages the enemy lifecycle (spawn, attach to scene, cleanup)
  - **Test**: `EnemyState` exists in `com.fps.enemy`; it extends `BaseAppState`; it has `initialize()` and `cleanup()` methods

- [x] **REQ-012-02**: On initialization, `EnemyState` spawns exactly one enemy using `BlockCharacterFactory.createBlockCharacter()` from `com.fps.character`
  - **Test**: `EnemyState.initialize()` calls the factory; the resulting Node is attached to `rootNode`

- [x] **REQ-012-03**: The enemy spawns at a fixed position on the map that is visible to the player from the default spawn point — approximately 10-15 units from map center in an open area
  - **Test**: The enemy spawn position is a named constant in `EnemyState`; the position is within the playable map area (within ±30 units per axis); the enemy is visible when the game launches

- [x] **REQ-012-04**: `CirclePatrolControl` class in package `com.fps.enemy` extends jME's `AbstractControl` and moves the enemy in a circular path
  - **Test**: `CirclePatrolControl` exists in `com.fps.enemy`; it extends `AbstractControl`; it has a `controlUpdate(float tpf)` method

- [x] **REQ-012-05**: The circular patrol uses angular velocity computed from linear speed and radius (`angularSpeed = speed / radius`); position is updated each frame using `sin`/`cos` with tpf-scaled angle advancement
  - **Test**: The patrol control has fields for `radius`, `speed`, and `center`; position is computed as `center + (radius * cos(angle), y, radius * sin(angle))`; `angle` advances by `angularSpeed * tpf` each frame

- [x] **REQ-012-06**: The enemy walks at 0.9× the player's base speed: `ENEMY_SPEED = MOVE_SPEED * 0.9f` (~1.8 units/sec)
  - **Test**: The enemy speed constant equals `PlayerControlState.MOVE_SPEED * 0.9f`; the enemy is noticeably slower than the player when observed side by side

- [x] **REQ-012-07**: The enemy always faces the direction of travel — it rotates around the Y axis to face tangent to the circle path
  - **Test**: Each frame, the enemy's local rotation is set to face the tangent direction of the circle (perpendicular to the radius); the enemy does not face the circle center or away from it

- [x] **REQ-012-08**: The enemy's `WalkAnimationControl` is set to walking (`setWalking(true)`) while patrolling so the limb animation plays continuously
  - **Test**: The `WalkAnimationControl` attached to the enemy character is in the walking state during patrol; arms and legs visibly swing

- [x] **REQ-012-09**: The patrol circle radius is a named constant with a sensible default (approximately 5 units) that produces an easily observable circular path
  - **Test**: `PATROL_RADIUS` constant exists; the enemy visibly walks in a circle that can be observed from the player's starting position

- [x] **REQ-012-10**: The enemy has no physics body — no `BetterCharacterControl`, no `RigidBodyControl`, no collision with the player or map geometry; movement is purely scene graph based (`setLocalTranslation`)
  - **Test**: The enemy Node has no physics controls attached; the player can walk through the enemy; the enemy walks through walls if its path intersects any

- [x] **REQ-012-11**: `EnemyState` is registered in `Main.simpleInitApp()` after `WeaponState` and before `HudState`
  - **Test**: In `Main.java`, `EnemyState` registration appears after `WeaponState` and before `HudState` in the AppState registration order

- [x] **REQ-012-12**: `EnemyState.cleanup()` properly detaches the enemy Node from the scene graph and removes all controls
  - **Test**: After cleanup, the enemy Node is no longer attached to `rootNode`; all controls are removed from the enemy Node

### Should Have (P2)

- [x] **REQ-012-13**: The patrol circle center is at the enemy's spawn position so the enemy patrols around its spawn point
  - **Test**: The patrol center matches the spawn position constant

### Could Have (P3)

_None for this epic._

### Won't Have (this iteration)

- Player-enemy collision — explicitly excluded per stakeholder ("no player-enemy interaction yet")
- Combat, damage, health systems — future PI
- Multiple enemies — one enemy only for this PI
- Pathfinding or obstacle avoidance — the enemy follows a fixed circle regardless of map geometry
- Enemy AI beyond circular patrol (aggro, chase, flee) — future PI
- Sound effects for enemy footsteps — future PI
- Enemy despawning or respawning — the single enemy persists for the entire session

## Scope Boundaries

### In Scope

- `EnemyState` in `com.fps.enemy` — AppState for enemy lifecycle
- `CirclePatrolControl` in `com.fps.enemy` — AbstractControl for circular patrol movement
- Enemy spawn at fixed map position
- `Main.java` update — one new `EnemyState` registration line
- Structural/reflective tests for both classes (KL-005)
- Integration with EPIC-011's `BlockCharacterFactory` and `WalkAnimationControl`

### Out of Scope

- Character model and animation — EPIC-011
- Player-enemy interaction of any kind — future PI
- Multiple enemy instances — future PI
- Physics-based enemy movement — not needed without collision
- Any modification to existing AppStates (PlayerControlState, MapState, etc.)

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-011 | blocks this epic | Needs `BlockCharacterFactory` and `WalkAnimationControl` from `com.fps.character` | pending |
| PI-001 through PI-004 | blocks this epic | Core app, physics, map, player movement must exist | resolved |

### External Dependencies

- None — uses jME built-in `AbstractControl`, `Node`, `FastMath`, `Quaternion`

## Open Questions

- None — SA consultation and stakeholder Q&A resolved all questions.

## Notes

- SA recommends direct scene graph positioning (`setLocalTranslation`) over `BetterCharacterControl` because: (1) no collision is needed; (2) circular patrol is fully deterministic; (3) avoids unnecessary physics complexity. When combat/collision is added in a future PI, the enemy can be given a `BetterCharacterControl` at that time.
- SA recommends `CirclePatrolControl` as an `AbstractControl` attached to the enemy Node — the Control pattern scales naturally to multiple enemies (each gets its own instance).
- The enemy position update uses `tpf` for angle advancement because this is direct scene graph positioning, NOT `BetterCharacterControl.setWalkDirection()`. This is the correct use of tpf (contrast with KL-018 which prohibits tpf with `setWalkDirection`).
- The enemy speed is derived from `PlayerControlState.MOVE_SPEED * 0.9f` to ensure the player can always outrun the enemy (stakeholder requirement).
- ADR-008 (created by SA) will document the scene-graph-only NPC movement pattern and when to use physics vs. direct positioning.

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (NPC AI), new AppState (`EnemyState`), new pattern (`AbstractControl` for patrol AI), decision to use direct positioning vs. physics
- **SA assessment**: Fully feasible. Recommends: (1) `EnemyState` (BaseAppState) for lifecycle, `CirclePatrolControl` (AbstractControl) for movement — separation of concerns; (2) direct `setLocalTranslation` positioning — no physics needed without collision; (3) angular velocity from `speed / radius` for physically correct circular motion; (4) tangent direction for facing (`currentAngle + π/2`); (5) `com.fps.enemy` package — enemy-specific, depends on `com.fps.character`; (6) registration in Main after WeaponState, before HudState. ADR-008 covers these decisions.
- **Resulting changes**: Added REQ-012-05 (explicit angular velocity formula) based on SA's physics correctness recommendation. Added REQ-012-10 (explicit no-physics requirement) to prevent accidental physics addition. Added REQ-012-12 (cleanup contract) based on SA's lifecycle management recommendation.

## PO Acceptance Record

- **Accepted / Rejected**: Accepted
- **Date**: 2026-02-23
- **If rejected**: _N/A_
- **Rejection cycle count**: 0
- **Notes**: All 12 P1 requirements (REQ-012-01 through REQ-012-12) satisfied. P2 requirement (REQ-012-13) also satisfied. Both tickets (TICKET-012-01, TICKET-012-02) passed CO review with zero must-fix findings. Implementation is clean, well-documented, and follows established project patterns (ADR-008, KL-005, KL-010). Ready for CO integration to `game/main`.

## Learnings

### Requirements insights

- _To be filled after epic completion_

### Scoping insights

- _To be filled after epic completion_

### Stakeholder communication

- _To be filled after epic completion_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (NPC architecture, patrol AI pattern, physics decision, AppState registration)
