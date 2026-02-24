# TICKET-014-04: Death Animation — DeathAnimationControl

## Epic: EPIC-014
## Stakeholder Request: On death, NPC tips over and disappears after a few seconds
## Status: `backlog`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-007-02

## Traceability

- **Stakeholder request**: Add a working weapon system with real hitscan damage, NPC health, tracer visuals, and NPC death animation
- **Epic**: [EPIC-014](../../epics/EPIC-014.md)
- **Requirements addressed**: REQ-014-07, REQ-014-08
- **Branch**: `ticket/EPIC-014-04` from `epic/EPIC-014`

## Description

Create `DeathAnimationControl` in `com.fps.enemy` extending `AbstractControl`. When attached to the enemy Node (by `EnemyHealthControl` upon death — TICKET-014-02), it:
1. Rotates the enemy Node 90° around the X axis over approximately 0.5–1.0 seconds (tipping over animation)
2. Waits 1–2 seconds after the tip-over completes
3. Calls `removeFromParent()` to remove the enemy from the scene graph

A `MAX_LIFETIME` failsafe constant ensures the enemy is forcibly removed regardless of animation state if the control has been active too long.

## Acceptance Criteria

- [ ] **AC-01**: `DeathAnimationControl` exists in `com.fps.enemy`, extends `AbstractControl`
- [ ] **AC-02**: The control rotates the enemy Node 90° around the X axis over ~0.5–1.0 seconds
- [ ] **AC-03**: After the tip-over animation completes, the control waits 1–2 seconds before removal
- [ ] **AC-04**: After the wait, `removeFromParent()` is called to remove the enemy from the scene graph
- [ ] **AC-05**: A `MAX_LIFETIME` failsafe constant exists; if exceeded, the enemy is forcibly removed
- [ ] **AC-06**: Structural tests verify: class exists, extends AbstractControl, rotation logic around X axis, 90° target, wait timer, removeFromParent() call, MAX_LIFETIME constant
- [ ] **AC-07**: `./gradlew check` passes and the application launches without errors via `cd game && ./run.sh`

## Technical Notes

- Use `Quaternion.fromAngleAxis()` for the rotation. The target angle is `FastMath.HALF_PI` (90°) around `Vector3f.UNIT_X`.
- The rotation should be smooth (interpolated over time using tpf), not instant.
- Consider using a state machine within the control: `TIPPING` → `WAITING` → `REMOVING`.
- See KL-028: jME scene graph composes parent and child rotations — the death rotation will compose correctly with any existing parent transforms.
- `removeFromParent()` handles cleanup from the scene graph. Note that `PlayerHealthState` holds a reference to the enemy — TICKET-014-05 adds guards for this.

## Dependencies

- **TICKET-014-02** (EnemyHealthControl triggers death sequence and attaches this control)

## SA Consultation Record

- **SA consulted at refinement**: Yes (epic-level)
- **Consultation trigger**: New control class (DeathAnimationControl)
- **SA guidance**: AbstractControl with MAX_LIFETIME failsafe. Simple X-axis rotation (not physics ragdoll). removeFromParent() for cleanup. State machine within control is fine for the 3-phase death sequence.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-014-04]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-014`
- **Ticket branch**: `ticket/EPIC-014-04`
- **Commit prefix**: `[TICKET-014-04]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- _To be filled by DEV_

### What didn't work / surprised me

- _To be filled by DEV_

### For future reference

- _To be filled by DEV_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (epic-level — death animation approach, failsafe pattern)
