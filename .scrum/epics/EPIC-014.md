# EPIC-014: Weapon Damage Pipeline, NPC Health, Tracers & Death Animation

## Status: `done`

## Stakeholder Request

> Add a working weapon system with real hitscan damage, NPC health, tracer visuals, and NPC death animation. Shooting should use hitscan (CS:GO style) — instant hit detection with a visual tracer, not physics projectiles. NPC has 100 HP, dies in 4 shots (25 damage per hit). On death: NPC tips over and disappears after a few seconds. No health bar on the NPC. No respawn or win condition after the NPC dies. Build on the existing weapon system (ammo, reload, muzzle flash all stay). Also: remove the chase disengage range entirely — once aggro'd (by proximity detection OR by being shot), the NPC chases until it dies.

## Epic Summary

Close the combat loop by connecting the existing weapon system to NPC health. When the player fires, a scene-graph raycast determines what was hit. If an enemy is hit, it takes 25 damage (4 shots to kill from 100 HP). A visual tracer (small elongated box) animates from the muzzle to the hit point. When an NPC reaches 0 HP, its behavior and walk animation are disabled, it tips over 90° via a death animation, and is removed from the scene graph after a short delay. Shooting an NPC from any distance immediately triggers its chase state. The existing disengage range is removed — once aggro'd, the NPC chases relentlessly until death.

## Business Value

This completes the core FPS combat loop: see enemy → aim → shoot → enemy takes damage → enemy dies. Combined with the existing hostile NPC (EPIC-013), the player now has both threat and agency. This is the most fundamental gameplay mechanic in any FPS and the foundation for all future combat features (multiple enemies, different weapons, headshots, etc.).

## Requirements

### Must Have (P1)

- [x] **REQ-014-01**: When the player fires (left-click while weapon is ready), a scene-graph ray is cast from the camera position in the camera's forward direction. The ray uses `Ray` + `collideWith()` on rootNode — NOT `physicsSpace.rayTest()`.
  - **Test**: Source uses `Ray`, `collideWith()`, `CollisionResults`. Source does NOT import or call `physicsSpace.rayTest()`.

- [x] **REQ-014-02**: When the ray hits a Geometry, the code walks up the scene graph (parent chain) to find an ancestor Node named `BlockCharacterFactory.CHARACTER_NODE`. If found, the hit is identified as an enemy hit.
  - **Test**: Source traverses parent chain and checks against the CHARACTER_NODE constant.

- [x] **REQ-014-03**: An `EnemyHealthControl` class exists in `com.fps.enemy` extending `AbstractControl`. It has: `takeDamage(int amount)`, `getHealth()` returning int, `isAlive()` returning boolean. Initial health is 100. Each shot deals 25 damage (4 shots to kill).
  - **Test**: Class exists, extends AbstractControl, has correct method signatures, initial health is 100, DAMAGE_PER_SHOT constant is 25.

- [x] **REQ-014-04**: `EnemyHealthControl` is attached to the enemy Node during construction in `EnemyState`.
  - **Test**: Source in EnemyState creates and attaches EnemyHealthControl to the enemy Node.

- [x] **REQ-014-05**: When a ray hit identifies an enemy, `WeaponState` retrieves the `EnemyHealthControl` from the hit enemy's Node and calls `takeDamage(25)`.
  - **Test**: Source gets EnemyHealthControl via `getControl()` and calls `takeDamage()`.

- [x] **REQ-014-06**: When `EnemyHealthControl` detects health ≤ 0, it triggers the death sequence: disables `EnemyBehaviorControl` on the same Node, disables `WalkAnimationControl` on the same Node, and attaches a `DeathAnimationControl` to the Node.
  - **Test**: Source disables EnemyBehaviorControl and WalkAnimationControl, creates and attaches DeathAnimationControl on death.

- [x] **REQ-014-07**: A `DeathAnimationControl` class exists in `com.fps.enemy` extending `AbstractControl`. It rotates the enemy Node 90° around the X axis over approximately 0.5–1.0 seconds (tipping over), then waits 1–2 seconds, then calls `removeFromParent()` to remove the enemy from the scene graph.
  - **Test**: Class exists, extends AbstractControl, source contains rotation logic (X axis, 90°), a wait timer, and `removeFromParent()` call.

- [x] **REQ-014-08**: `DeathAnimationControl` has a `MAX_LIFETIME` failsafe constant. If the control has been active longer than this duration, the enemy is forcibly removed from the scene graph regardless of animation state.
  - **Test**: MAX_LIFETIME constant exists, source contains a time-based failsafe removal.

- [x] **REQ-014-09**: A `TracerControl` class exists in `com.fps.weapon` extending `AbstractControl`. It is attached to a small elongated Box geometry (approximately 0.05 × 0.05 × 0.2 units) with an `Unshaded.j3md` yellow or white material. The tracer lerps from the muzzle position to the hit point, then self-removes via `removeFromParent()`.
  - **Test**: Class exists, extends AbstractControl, source creates Box geometry with Unshaded material, contains lerp logic and removeFromParent().

- [x] **REQ-014-10**: A `TracerFactory` class (or static factory method) exists in `com.fps.weapon` that creates the tracer Geometry with the TracerControl attached, ready to be attached to the scene graph.
  - **Test**: Factory class/method exists, returns a Spatial with TracerControl attached.

- [x] **REQ-014-11**: When the player fires and a hit is detected, a tracer is spawned (via TracerFactory) from the weapon muzzle position to the hit point and attached to rootNode.
  - **Test**: Source creates tracer on fire, attaches to rootNode, passes muzzle and hit positions.

- [x] **REQ-014-12**: `TracerControl` has a `MAX_LIFETIME` failsafe constant. If the tracer has not reached its target within this duration, it is forcibly removed.
  - **Test**: MAX_LIFETIME constant exists, source contains failsafe removal logic.

- [x] **REQ-014-13**: `PlayerHealthState` is guarded against dead or removed enemies. When checking enemy distance for contact damage, it verifies the enemy is still alive (via `EnemyHealthControl.isAlive()`) and still in the scene graph (parent is not null) before applying damage.
  - **Test**: Source checks `isAlive()` or parent null before applying contact damage to the player.

- [x] **REQ-014-14**: The disengage range in `EnemyBehaviorControl` is removed. Once the NPC enters CHASE state (either by proximity detection at 5 units OR by being shot), it chases the player indefinitely until the NPC dies. The `DETECTION_LOSE_RANGE` constant (7 units) is removed or made ineffective.
  - **Test**: Source does NOT contain logic to transition from CHASE back to PATROL based on distance. The DETECTION_LOSE_RANGE constant is removed or the transition-to-PATROL-on-distance logic is removed.

- [x] **REQ-014-15**: `EnemyBehaviorControl` has a public `alertToPlayer()` method that immediately transitions the NPC to CHASE state regardless of current distance. This is called by `WeaponState` when a shot hits the enemy.
  - **Test**: Method `alertToPlayer()` exists on EnemyBehaviorControl, source sets state to CHASE. WeaponState calls alertToPlayer() on hit.

- [x] **REQ-014-16**: When the ray does NOT hit an enemy (hits world geometry or nothing), no damage is dealt. A tracer is still spawned from the muzzle to the hit point (or to a max-range point if nothing is hit).
  - **Test**: Source handles the no-enemy-hit case without calling takeDamage(). Tracer is spawned regardless of what was hit.

### Should Have (P2)

- [x] **REQ-014-17**: The hit detection logic in `WeaponState` is extracted into a well-defined private method (e.g., `performHitDetection()` or similar), keeping the `fire()` method manageable.
  - **Test**: Source has a separate method for hit detection logic, called from the fire path.

- [x] **REQ-014-18**: When the ray hits nothing (no collision at all), the tracer travels to a point at maximum weapon range along the camera's forward direction. A `MAX_RANGE` constant defines this distance.
  - **Test**: MAX_RANGE constant exists, source calculates a max-range point when no collision occurs.

### Could Have (P3)

- [ ] **REQ-014-19**: A brief visual hit marker on the HUD (e.g., crosshair flash or small indicator) when a shot successfully damages an enemy.
  - **Test**: Source in HudState or WeaponState contains hit marker display logic.

### Won't Have (this iteration)

- **Headshot detection / body-part-specific damage**: All hits deal 25 damage regardless of which body part is hit. The scene-graph traversal enables future headshot detection by checking geometry names (HEAD, BODY, etc.), but differential damage is deferred.
- **NPC health bar**: The player cannot see remaining NPC health. No floating health bar or HUD indicator.
- **NPC respawn**: Once dead, the NPC stays dead. No respawn system.
- **Win condition**: Nothing happens after the NPC dies. No victory screen, no next level.
- **Multiple weapon damage values**: All weapons (currently only handgun) deal the same 25 damage. Weapon-specific damage stats are deferred.
- **Physics-based ragdoll**: Death uses a simple tip-over rotation, not physics ragdoll simulation.
- **Impact particles / blood effects**: No visual effect at the hit point on the enemy. Deferred for visual polish.

## Scope Boundaries

### In Scope

- Scene-graph raycast hit detection in WeaponState
- Enemy identification via parent-chain traversal to CHARACTER_NODE
- `EnemyHealthControl` (health, damage, death trigger)
- `DeathAnimationControl` (tip-over rotation, delayed removal)
- `TracerControl` + `TracerFactory` (visual bullet tracer)
- `alertToPlayer()` on EnemyBehaviorControl (aggro on hit)
- Removal of disengage range (relentless chase once aggro'd)
- Guard in PlayerHealthState against dead/removed enemies
- Tracer spawning on all shots (hit or miss)

### Out of Scope

- Body-part-specific damage (headshots)
- NPC health bar or damage numbers
- NPC respawn or wave spawning
- Win/lose conditions beyond existing "You Died"
- Multiple weapon types with different damage values
- Physics projectiles, bullet drop, or travel time
- Impact visual effects (sparks, blood, decals)
- Sound effects for hit/death (existing weapon sounds remain)

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-013 | blocks this epic | EnemyBehaviorControl, PlayerHealthState, EnemyState — all modified by this epic | resolved (done) |
| EPIC-009 | blocks this epic | WeaponState, weapon model, muzzle flash — extended by this epic | resolved (done) |
| EPIC-011 | blocks this epic | BlockCharacterFactory, CHARACTER_NODE constant — used for hit identification | resolved (done) |
| EPIC-007 | blocks this epic | HudState — potential hit marker addition (P3) | resolved (done) |

### External Dependencies

- None. All implementation uses existing jME3 APIs (Ray, CollisionResults, AbstractControl, Unshaded.j3md).

## Open Questions

- None — all questions resolved during stakeholder Q&A and SA consultation.

## Notes

- **SA recommends ADR-010** ("Weapon Damage Pipeline, NPC Health, and Combat Feedback") — separate from ADR-009 (pathfinding/AI). SA will draft during execution.
- **Scene-graph ray picking rationale**: NPC has no physics body (ADR-009), so `physicsSpace.rayTest()` would miss it entirely. Scene-graph ray (`collideWith()` on rootNode) hits all Geometry including enemy body parts.
- **Cross-package dependencies introduced**: `com.fps.weapon` → `com.fps.enemy` (EnemyHealthControl.takeDamage()) and `com.fps.weapon` → `com.fps.character` (BlockCharacterFactory.CHARACTER_NODE). Monitor these; if more consumers emerge, introduce a `Damageable` interface.
- **WeaponState is growing**: Currently handles input, switching, recoil/reload, muzzle flash, sound. This epic adds raycasting, hit identification, damage delivery, and tracer spawning. REQ-014-17 (P2) requests extracting hit detection to a separate method at minimum.
- **Death cleanup**: When enemy is removed from scene graph, `PlayerHealthState` still holds a reference for contact damage. REQ-014-13 guards against this with `isAlive()` / parent null check.
- **WeaponState.fire() currently has NO raycast**: The existing code only fires muzzle flash + sound + recoil. Hit detection is being added from scratch.
- **Disengage removal**: REQ-014-14 removes the 7-unit DETECTION_LOSE_RANGE. This is a stakeholder-approved simplification — once aggro'd, NPC chases until death. The 5-unit DETECTION_RANGE for initial proximity detection remains.
- **SA suggested ticket ordering**: Hit detection → NPC health + damage → Tracers → Death animation → Integration/guards.
- **Relevant KL entries**: KL-005 (structural tests), KL-006 (particle burst pattern), KL-007 (camera-following node), KL-025 (Spatial vs Node type safety), KL-020 (Unshaded for tracers).

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New capability — weapon damage pipeline, NPC health/death system, combat feedback visuals
- **SA assessment**: FEASIBLE. Recommends scene-graph ray picking (not physics raycast — NPC has no physics body per ADR-009). New `EnemyHealthControl` as AbstractControl (SRP — separate from EnemyBehaviorControl). `TracerControl` on Box geometry with Unshaded material. `DeathAnimationControl` for tip-over sequence. Direct control lookup via scene-graph traversal for damage communication (no event bus — premature for 1 producer, 1 consumer). `alertToPlayer()` method on EnemyBehaviorControl for aggro-on-hit. ADR-010 recommended.
- **Resulting changes**:
  - REQ-014-01 specifies scene-graph ray (not physics ray) per SA recommendation
  - REQ-014-02 uses parent-chain traversal to CHARACTER_NODE per SA recommendation
  - REQ-014-06 has EnemyHealthControl orchestrate death (disable controls + attach DeathAnimationControl) per SA's SRP recommendation
  - REQ-014-08 and REQ-014-12 have MAX_LIFETIME failsafes per SA recommendation
  - REQ-014-15 uses alertToPlayer() approach per SA recommendation
  - REQ-014-17 (P2) requests WeaponState method extraction per SA concern about growing responsibility

## PO Acceptance Record

- **Accepted / Rejected**: Accepted
- **If rejected**: _N/A_
- **Rejection cycle count**: 0

## Learnings

### Requirements insights

- The 16 P1 + 2 P2 structure worked well. SA consultation shaped 6 requirements directly (REQ-014-01 scene-graph ray, -02 parent traversal, -06 death orchestration in EnemyHealthControl, -08/-12 MAX_LIFETIME failsafes, -15 alertToPlayer, -17 method extraction). This continues the pattern from EPIC-013 where SA consultation before writing requirements is essential.
- The stakeholder's confirmation to remove the disengage range (REQ-014-14) was a good example of KL-014 — PO identified a conflict between aggro-on-hit and the existing hysteresis system, proposed a simpler solution (remove disengage entirely), and got sign-off. The result is cleaner code and better gameplay.
- REQ-014-13 (dead enemy guard) was a critical safety requirement that might have been missed without SA's proactive identification of the cross-reference hazard.

### Scoping insights

- Epic was well-sized at 21 story points across 5 tickets and 2 sprints — identical to EPIC-013. SA's ticket ordering proved optimal again.
- P3 hit marker (REQ-014-19) was correctly scoped as Could Have — it was not delivered, which is fine for a P3. The core combat loop is complete without it.
- The decision to scope out headshots, health bars, and respawn kept the epic focused on the fundamental combat loop. All of these are natural follow-up epics.

### Stakeholder communication

- Three rounds of stakeholder Q&A were needed: initial feature request → clarifying questions (7 answers) → aggro-on-hit confirmation with PO recommendation to remove disengage. The stakeholder's responses were clear and decisive throughout.
- PO's recommendation to remove the disengage range was well-received — proactive contradiction per KL-014 added value rather than creating friction.

### Promoted to KNOWLEDGE.md

- _None (no new broadly-applicable learnings identified)_

---

**Created by**: PO
**Date**: 2026-02-24
**Consulted**: SA (feasibility — raycast approach, health/damage architecture, tracer visuals, death animation, aggro-on-hit, ADR-010)
