# TICKET-013-03: PlayerHealthState with Distance-based Damage

## Epic: EPIC-013
## Stakeholder Request: Need a health system for the player. Collision between NPC and player causes continuous damage. At 0 HP: freeze game and display "You Died".
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-006-02

## Traceability

- **Stakeholder request**: "Need a health system for the player. Collision between NPC and player causes continuous damage. At 0 HP: freeze game and display 'You Died'. Wire the existing HUD health display to real health."
- **Epic**: [EPIC-013](../../epics/EPIC-013.md)
- **Requirements addressed**: REQ-013-13, REQ-013-14, REQ-013-15, REQ-013-18, REQ-013-24 (P2), REQ-013-25 (P2)
- **Branch**: `ticket/EPIC-013-03` from `epic/EPIC-013`

## Description

Create `PlayerHealthState` in `com.fps.player` as a new `BaseAppState` that owns the player's health value and manages distance-based contact damage from enemies.

**Health system**: Player starts with 100 HP (`MAX_HEALTH`). Health is an integer value accessible via `getHealth()` and `getMaxHealth()`. An `isAlive()` method returns `health > 0`.

**Distance-based damage** (REQ-013-14, ADR-009 Decision 2): Each frame in `update(float tpf)`, `PlayerHealthState` checks the distance between the player and the enemy. When distance is below `DAMAGE_RADIUS` (~1.2-1.5 units, named constant), continuous damage is applied: `health -= DAMAGE_PER_SECOND * tpf`. Health is clamped to 0 (no negative health). This is a frame-rate-independent DPS model.

**Death state** (REQ-013-15): When health reaches 0:
1. Zero out the player's `BetterCharacterControl.setWalkDirection(Vector3f.ZERO)` BEFORE disabling movement (REQ-013-25, P2) — prevents physics drift after death.
2. Disable `PlayerControlState` — freezes player movement and camera.
3. Disable `PlayerInputState` — prevents input processing.
4. Disable `EnemyState` — freezes the enemy. Per REQ-013-24 (P2), `EnemyState.onDisable()` should disable all controls on the enemy Node.
5. The death state is signaled via `isAlive()` returning false — `HudState` reads this to display "You Died" (handled in TICKET-013-04).

**Collision model** (ADR-009 Decision 2): Distance-based collision detection, no physics body on NPC. The damage check lives in `PlayerHealthState` (player domain), not in the enemy — the player owns its own damage intake. `PlayerHealthState` gets the enemy position by querying `EnemyState` for the enemy spatial's world translation.

**Registration in Main.java** (REQ-013-18): `PlayerHealthState` is registered after `EnemyState` and before `HudState`. Updated registration order: BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → EnemyState → **PlayerHealthState** → HudState → DebugState.

**EnemyState API**: `EnemyState` needs a public method to provide the enemy Spatial (or its world translation) so `PlayerHealthState` can compute distance. A `getEnemySpatial()` or similar accessor method should be added to `EnemyState`.

## Acceptance Criteria

- [ ] **AC-01**: `PlayerHealthState` class exists in `com.fps.player`, extends `BaseAppState`.
- [ ] **AC-02**: `getHealth()` returns `int`, initial value is 100. `MAX_HEALTH` named constant exists with value 100.
- [ ] **AC-03**: `isAlive()` method exists and returns `true` when health > 0, `false` when health <= 0.
- [ ] **AC-04**: `DAMAGE_RADIUS` named constant exists (~1.2-1.5 units). Source contains distance check between player and enemy positions.
- [ ] **AC-05**: `DAMAGE_PER_SECOND` named constant exists. Source contains damage calculation using `DAMAGE_PER_SECOND * tpf` for frame-rate-independent continuous damage.
- [ ] **AC-06**: Health is clamped to 0 — never goes negative.
- [ ] **AC-07**: When health reaches 0, source disables `PlayerControlState`, `PlayerInputState`, and `EnemyState` (freezing the game).
- [ ] **AC-08**: (P2) Before disabling `PlayerControlState` on death, source calls `setWalkDirection(Vector3f.ZERO)` or equivalent on the player's `BetterCharacterControl` to prevent physics drift.
- [ ] **AC-09**: `PlayerHealthState` is registered in `Main.java` after `EnemyState` and before `HudState`.
- [ ] **AC-10**: Source does NOT import `GhostControl`, `PhysicsCollisionListener`, or `BetterCharacterControl` in `PlayerHealthState` (the damage check uses distance, not physics collision — note: accessing player's BCC for walkDirection zeroing is via PlayerControlState, not direct import).
- [ ] **AC-11**: `EnemyState` has a public method to provide the enemy Spatial or its world translation for distance checking.
- [ ] **AC-12**: All tests pass with `./gradlew check`. No regressions in existing tests.
- [ ] **AC-13**: Application launches successfully with `./run.sh`. Player takes continuous damage when near the enemy. When health reaches 0, the game freezes (player can't move, enemy stops).

## Technical Notes

- ADR-009 Decision 2 (distance-based collision) and Decision 3 (PlayerHealthState architecture) govern this implementation.
- KL-010: BaseAppState pattern — `PlayerHealthState` follows symmetric `initialize()`/`cleanup()`.
- KL-018: `setWalkDirection()` does NOT use tpf — the zeroing call is just `setWalkDirection(Vector3f.ZERO)`.
- The cross-domain dependency (`PlayerHealthState` reads enemy position from `EnemyState`) is a read-only query, acceptable per ADR-009.
- Single-enemy assumption: damage check assumes one enemy. Known limitation per ADR-009 — fix is straightforward when multi-enemy is added.
- `PlayerHealthState` accesses sibling AppStates via `getState()` for death-freeze disabling. This is standard jME AppState interaction.

## Dependencies

- **TICKET-013-02**: Requires `EnemyBehaviorControl` and updated `EnemyState` to be in place. `EnemyState` needs the `getEnemySpatial()` accessor and `onDisable()` implementation from TICKET-013-02.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New AppState, cross-domain dependency (player→enemy), health/damage architecture
- **SA guidance**: ADR-009 Decision 2 and Decision 3 — dedicated `PlayerHealthState` in `com.fps.player`. Distance-based collision. Damage in player domain. Death via disabling sibling AppStates. Registration after EnemyState, before HudState.
- **SA consulted during implementation**: No — implementation followed ADR-009 Decisions 2 and 3 exactly. The `stopMovement()` method on PlayerControlState was a minor addition consistent with ADR-009's guidance to zero walkDirection through PlayerControlState rather than importing BetterCharacterControl directly. No new libraries, patterns, or structural changes were introduced.

## Definition of Done

This is the **single source of truth** for ticket completion. A ticket is done when:

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-013-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: All code branches are in the `game/` submodule (see [BRANCHING.md](../../BRANCHING.md))
- **Epic branch**: `epic/EPIC-013`
- **Ticket branch**: `ticket/EPIC-013-03`
- **Commit prefix**: `[TICKET-013-03]` (see [BRANCHING.md](../../BRANCHING.md) for conventions)

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- ADR-009 Decisions 2 and 3 provided extremely clear architectural guidance — the implementation was a near-direct transcription of the ADR. No ambiguity in design.
- Adding `stopMovement()` to PlayerControlState cleanly encapsulates the BetterCharacterControl interaction, keeping PlayerHealthState free of physics imports (AC-10).
- The sub-integer damage accumulation pattern (tracking `damageFraction` separately from the integer `health`) ensures no DPS is lost to integer truncation at high frame rates.
- Structural/reflective tests (KL-005) effectively verify all acceptance criteria without needing a running jME Application.

### What didn't work / surprised me

- The damage calculation needed sub-integer tracking: with 25 DPS and 60fps, each frame deals ~0.4 HP. Without fractional accumulation, integer truncation would make the player effectively invulnerable. The `damageFraction` field resolves this cleanly.

### What didn't work / surprised me

- Nothing surprised me significantly. The ticket was well-scoped and the ADR covered all design decisions.

### For future reference

- When doing continuous DPS with integer health, always accumulate fractional damage separately and convert to integer damage only when the fraction exceeds 1.0. This avoids frame-rate-dependent damage due to integer truncation.
- The `stopMovement()` pattern on PlayerControlState is reusable for any future scenario that needs to halt player movement from outside (e.g., cutscenes, stun effects).
- KL-026 compliance: source-level absence tests must not name the forbidden class in Javadoc comments within the tested file. The test file can name them in assertion messages since that's test code, not production code.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-009 — health/damage architecture, distance-based collision, death state design)
