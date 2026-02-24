# TICKET-014-05: Integration Guards & Aggro-on-Hit

## Epic: EPIC-014
## Stakeholder Request: Guard against dead enemies, remove chase disengage range, and make NPC aggro when shot
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-007-02

## Traceability

- **Stakeholder request**: Add a working weapon system with real hitscan damage, NPC health, tracer visuals, and NPC death animation
- **Epic**: [EPIC-014](../../epics/EPIC-014.md)
- **Requirements addressed**: REQ-014-13, REQ-014-14, REQ-014-15
- **Branch**: `ticket/EPIC-014-05` from `epic/EPIC-014`

## Description

Three integration-level changes that complete the combat loop:

1. **PlayerHealthState guard** (REQ-014-13): When checking enemy distance for contact damage, verify the enemy is still alive (`EnemyHealthControl.isAlive()`) and still in the scene graph (parent is not null) before applying damage. This prevents damage from dead/removed enemies.

2. **Remove disengage range** (REQ-014-14): Remove the `DETECTION_LOSE_RANGE` constant and/or the logic in `EnemyBehaviorControl` that transitions from CHASE back to PATROL based on distance. Once the NPC enters CHASE state (by proximity or by being shot), it chases until death.

3. **Aggro on hit** (REQ-014-15): Add `alertToPlayer()` method to `EnemyBehaviorControl` that immediately transitions the NPC to CHASE state regardless of distance. `WeaponState` calls this method when a shot hits the enemy. This means shooting an NPC from any distance triggers chase.

## Acceptance Criteria

- [ ] **AC-01**: `PlayerHealthState` checks `EnemyHealthControl.isAlive()` and verifies the enemy's parent is not null before applying contact damage
- [ ] **AC-02**: `EnemyBehaviorControl` does NOT contain logic to transition from CHASE back to PATROL based on distance. The `DETECTION_LOSE_RANGE` constant is removed or the distance-based de-aggro logic is removed
- [ ] **AC-03**: `EnemyBehaviorControl` has a public `alertToPlayer()` method that sets the state to CHASE
- [ ] **AC-04**: `WeaponState` calls `alertToPlayer()` on the enemy's `EnemyBehaviorControl` when a shot hits the enemy
- [ ] **AC-05**: When an NPC is shot from beyond DETECTION_RANGE (5 units), it immediately enters CHASE and pursues indefinitely
- [ ] **AC-06**: When an NPC dies and is removed from the scene, the player does NOT take contact damage from the dead/removed NPC
- [ ] **AC-07**: Structural tests verify: isAlive() check in PlayerHealthState source, absence of CHASE→PATROL distance transition, alertToPlayer() method existence, alertToPlayer() call in WeaponState
- [ ] **AC-08**: `./gradlew check` passes and the application launches without errors via `cd game && ./run.sh`

## Technical Notes

- `PlayerHealthState` currently holds a reference to the enemy via `EnemyState.getEnemySpatial()`. After the enemy is removed from the scene graph (`removeFromParent()`), the reference still exists but `spatial.getParent() == null`. The guard must check both `isAlive()` and parent presence.
- `EnemyBehaviorControl` has `DETECTION_LOSE_RANGE = 7.0f` and logic that transitions from CHASE to PATROL when player distance exceeds this. Remove the transition, keep DETECTION_RANGE for initial proximity detection.
- `alertToPlayer()` should be a simple state setter — `this.state = State.CHASE`. It may also need to cancel any current patrol movement.
- WeaponState already has a reference path to the enemy Node (from hit detection in TICKET-014-01). Use `getControl(EnemyBehaviorControl.class)` on the hit enemy Node.

## Dependencies

- **TICKET-014-01** (hit detection — provides enemy Node for alertToPlayer() call)
- **TICKET-014-02** (EnemyHealthControl — provides isAlive() for guards)
- **TICKET-014-04** (DeathAnimationControl — enemy removal triggers the need for guards)

## SA Consultation Record

- **SA consulted at refinement**: Yes (epic-level)
- **Consultation trigger**: Cross-state integration, behavioral change to existing control
- **SA guidance**: Guard PlayerHealthState against dead enemies. Direct method call for alertToPlayer() (no event bus needed). Removing disengage is a simplification that reduces complexity. Cross-package dep weapon→enemy already established.
- **SA consulted during implementation**: Not needed — changes were straightforward per SA guidance at refinement

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-014-05]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-014`
- **Ticket branch**: `ticket/EPIC-014-05`
- **Commit prefix**: `[TICKET-014-05]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- All three integration changes (guard, disengage removal, aggro-on-hit) were cleanly independent — each touched a different source file's logic with minimal overlap
- Removing `transitionToPatrol()` and `DETECTION_LOSE_RANGE` was a clean simplification — no cascading breakage in the behavior control
- The `alertToPlayer()` method pattern (check state before transitioning) avoids redundant `transitionToChase()` calls when already chasing

### What didn't work / surprised me

- Existing tests for `DETECTION_LOSE_RANGE` needed to be updated to absence tests — straightforward but required careful attention to ensure no test was left referencing the removed constant
- KL-026 applies here: the absence test for `transitionToPatrol` must skip comment lines to avoid false matches in Javadoc

### For future reference

- When removing behavior (like disengage), convert existing presence tests to absence tests (`assertThrows(NoSuchFieldException.class, ...)`) rather than just deleting them — the test now documents the deliberate removal
- The cross-package guard pattern (PlayerHealthState checking EnemyHealthControl.isAlive()) is reusable for any future cross-domain liveness check

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (epic-level — guard patterns, aggro-on-hit, disengage removal)
