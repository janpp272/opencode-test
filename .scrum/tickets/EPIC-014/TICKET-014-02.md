# TICKET-014-02: NPC Health, Damage & Death Trigger

## Epic: EPIC-014
## Stakeholder Request: NPC has 100 HP, dies in 4 shots (25 damage per hit). On death, behavior and walk animation are disabled, death animation is triggered.
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-007-01

## Traceability

- **Stakeholder request**: Add a working weapon system with real hitscan damage, NPC health, tracer visuals, and NPC death animation
- **Epic**: [EPIC-014](../../epics/EPIC-014.md)
- **Requirements addressed**: REQ-014-03, REQ-014-04, REQ-014-05, REQ-014-06
- **Branch**: `ticket/EPIC-014-02` from `epic/EPIC-014`

## Description

Create `EnemyHealthControl` in `com.fps.enemy` extending `AbstractControl`. It manages NPC health (100 HP), accepts damage (25 per shot), and orchestrates the death sequence when health reaches 0. On death, it disables `EnemyBehaviorControl` and `WalkAnimationControl` on the same Node, and attaches a `DeathAnimationControl` (created in TICKET-014-04, but this ticket creates a placeholder reference so the code compiles — or DEV may structure it so this ticket creates the full `DeathAnimationControl` inline).

Wire `EnemyHealthControl` into `EnemyState` (attach to enemy Node during construction). Wire `WeaponState` to call `takeDamage(25)` on the enemy's `EnemyHealthControl` when a ray hit identifies an enemy (using the hit detection from TICKET-014-01).

## Acceptance Criteria

- [x] **AC-01**: `EnemyHealthControl` exists in `com.fps.enemy`, extends `AbstractControl`
- [x] **AC-02**: `EnemyHealthControl` has methods: `takeDamage(int amount)`, `getHealth()` returning int, `isAlive()` returning boolean
- [x] **AC-03**: Initial health is 100 (`MAX_HEALTH = 100`). A `DAMAGE_PER_SHOT` constant equals 25
- [x] **AC-04**: `EnemyHealthControl` is attached to the enemy Node in `EnemyState` during construction
- [x] **AC-05**: When a ray hit identifies an enemy (TICKET-014-01), `WeaponState` retrieves `EnemyHealthControl` via `getControl()` and calls `takeDamage(25)`
- [x] **AC-06**: When health ≤ 0, the death sequence fires: `EnemyBehaviorControl` is disabled, `WalkAnimationControl` is disabled, and `DeathAnimationControl` is attached to the Node
- [x] **AC-07**: Structural tests verify: class exists, extends AbstractControl, correct method signatures, initial health is 100, DAMAGE_PER_SHOT is 25, death sequence disables controls
- [x] **AC-08**: `./gradlew check` passes and the application launches without errors via `cd game && ./run.sh`

## Technical Notes

- `EnemyHealthControl` should follow the constructor injection pattern (KL, ADR-009 Decision 4) — no runtime state lookup in `controlUpdate()`.
- The death sequence is triggered from within `takeDamage()` when health drops to ≤ 0. It uses `spatial.getControl()` to find sibling controls on the same Node.
- `WeaponState` will need to import `EnemyHealthControl` from `com.fps.enemy` — this is a deliberate cross-package dependency noted in the epic.
- DEV decides whether `DeathAnimationControl` is created in this ticket or in TICKET-014-04. If in TICKET-014-04, this ticket should compile without it (e.g., conditional check or the death sequence just disables controls without attaching the animation yet).

## Dependencies

- **TICKET-014-01** (hit detection — provides the enemy Node reference for damage dealing)

## SA Consultation Record

- **SA consulted at refinement**: Yes (epic-level)
- **Consultation trigger**: New control class (EnemyHealthControl), cross-package dependency weapon→enemy
- **SA guidance**: Separate control for health (SRP — not mixed into EnemyBehaviorControl). Direct control lookup via `getControl()` for damage communication. Cross-package dep weapon→enemy is acceptable for 1 producer/1 consumer; monitor for future `Damageable` interface need.
- **SA consulted during implementation**: No — implementation followed ADR-010 Decisions 3 and 4 exactly (EnemyHealthControl as separate AbstractControl, direct getControl() lookup for damage communication). No new patterns or libraries introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-014-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-014`
- **Ticket branch**: `ticket/EPIC-014-02`
- **Commit prefix**: `[TICKET-014-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- ADR-010 was very clear on the architecture — Decisions 3 and 4 mapped directly to implementation with no ambiguity. The `getControl()` sibling lookup pattern for death orchestration was clean and required no new infrastructure.
- Creating a minimal `DeathAnimationControl` stub (empty `controlUpdate`/`controlRender`) allowed the full death sequence wiring to compile and be tested structurally, deferring animation details to TICKET-014-04.
- TICKET-014-01's hit detection (parent-chain traversal to `CHARACTER_NODE`) provided the exact enemy Node reference needed — the damage wiring was a straightforward addition of 4 lines to `performHitDetection()`.

### What didn't work / surprised me

- No surprises — the 5-point estimate was accurate. The work was largely mechanical: one new control, one stub, two single-point modifications (EnemyState, WeaponState), and structural tests.

### For future reference

- The `EnemyHealthControl.takeDamage()` method includes an early return guard for already-dead enemies (`if (health <= 0) return`). This prevents double-triggering the death sequence if multiple shots land on the same frame or after death. Future tickets dealing with multi-enemy scenarios should preserve this guard.
- The cross-package import `com.fps.weapon → com.fps.enemy.EnemyHealthControl` is now established. Per ADR-010 Decision 8, if a third dependency is added from weapon to enemy, consider a `Damageable` interface refactor.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (epic-level — health/damage architecture, SRP, cross-package deps)
