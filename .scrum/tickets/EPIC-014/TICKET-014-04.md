# TICKET-014-04: Death Animation — DeathAnimationControl

## Epic: EPIC-014
## Stakeholder Request: On death, NPC tips over and disappears after a few seconds
## Status: `review`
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

- [x] **AC-01**: `DeathAnimationControl` exists in `com.fps.enemy`, extends `AbstractControl`
- [x] **AC-02**: The control rotates the enemy Node 90° around the X axis over ~0.75 seconds (TIP_DURATION)
- [x] **AC-03**: After the tip-over animation completes, the control waits 1.5 seconds (WAIT_DURATION) before removal
- [x] **AC-04**: After the wait, `removeFromParent()` is called to remove the enemy from the scene graph
- [x] **AC-05**: A `MAX_LIFETIME = 5.0f` failsafe constant exists; if exceeded, the enemy is forcibly removed
- [x] **AC-06**: 19 structural tests verify: class hierarchy, constants, Phase enum, rotation logic, removeFromParent(), MAX_LIFETIME
- [x] **AC-07**: `./gradlew check` passes (BUILD SUCCESSFUL) and the application launches without errors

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
- **SA consulted during implementation**: Not needed — implementation followed SA's epic-level guidance exactly (AbstractControl, X-axis rotation via fromAngleAxis, Phase enum state machine, MAX_LIFETIME failsafe, removeFromParent for cleanup). No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-014-04]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in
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

- The Phase enum state machine (TIPPING → WAITING → REMOVING) made the control logic clean and easy to follow — each phase is a separate case with clear entry/exit conditions.
- Using `Quaternion.fromAngleAxis(currentAngle, Vector3f.UNIT_X)` with linear interpolation (progress = phaseTime / TIP_DURATION) produced a smooth tip-over animation without needing slerp or complex interpolation.
- The MAX_LIFETIME failsafe was trivial to implement as a top-of-update check — it fires before the phase switch, guaranteeing removal regardless of state.
- KL-028 confirmed that applying rotation on the parent Node composes correctly with child geometry — no special handling needed.

### What didn't work / surprised me

- Nothing surprising — the stub from TICKET-014-02 was well-structured, and the ADR-010 Decision 6 spec was clear enough to implement directly.

### For future reference

- The linear interpolation for tip-over looks acceptable for block characters. If smoother easing is desired later (ease-in/out), replace `progress` with a smoothstep function — the rest of the control logic stays the same.
- The rotation pivot is at the Node's local origin. For the current block character model (origin at feet), this produces a natural feet-pivot tip-over. If future characters have a different origin point, the pivot may need adjustment via a translation offset before rotation.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (epic-level — death animation approach, failsafe pattern)
