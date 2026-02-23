# TICKET-009-03: Mid-Air Movement Lockout and Airborne Velocity Preservation

## Epic: EPIC-009
## Stakeholder Request: If the player jumps he cannot affect the normal physical forces — no movement or acceleration/deceleration mid-air
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-004-01

## Traceability

- **Stakeholder request**: If the player jumps he cannot affect the normal physical forces that would determine the flight and landing, so no movement or acceleration/deceleration mid-air. (from EPIC-009 > Stakeholder Request)
- **Epic**: [EPIC-009](../../epics/EPIC-009.md)
- **Requirements addressed**: REQ-009-08, REQ-009-09, REQ-009-10, REQ-009-11, REQ-009-14
- **Branch**: `ticket/EPIC-009-03` from `epic/EPIC-009`

## Description

Implement the grounded/airborne movement state machine per ADR-007 Decision 1 and 3. When the player is airborne (after jumping or falling), WASD input has no effect on movement direction or speed — the player follows a ballistic arc determined by velocity at the moment of leaving the ground. This ticket adds:

1. **Mid-air movement lockout**: When `isOnGround()` returns false, WASD input does not affect movement direction or speed. The player carries the velocity they had at the moment they left the ground (REQ-009-08).
2. **Airborne velocity preservation**: At the moment of leaving the ground, store the current movement direction (normalized) and speed (scalar) in `airborneDirection` and `airborneSpeed` fields. While airborne, call `setWalkDirection(airborneDirection * airborneSpeed * tpf)` each frame (REQ-009-09).
3. **Sprint/sneak ignored while airborne**: Key state is tracked but not applied to speed until the player lands. Pressing sprint while airborne does not change airborne speed — the modifier applies only after landing (REQ-009-10).
4. **isOnGround() as authoritative signal**: Use `BetterCharacterControl.isOnGround()` each frame — no manual `isAirborne` boolean (REQ-009-11).
5. **Jump guard**: Jump is only allowed when `isOnGround()` returns true — pressing spacebar while airborne has no effect, preventing double-jumping (REQ-009-14).

### Files to modify:
- Modify: `src/main/java/com/fps/player/PlayerControlState.java` (add grounded/airborne branching, airborneDirection/airborneSpeed fields, jump guard)
- Create or modify: `src/test/java/com/fps/player/AirborneMovementTest.java` (structural/reflective tests)

## Acceptance Criteria

- [ ] **AC-01**: After jumping, pressing/releasing WASD keys has no effect on the player's trajectory; the player follows a ballistic arc determined by velocity at the moment of the jump (REQ-009-08)
- [ ] **AC-02**: `airborneDirection` and `airborneSpeed` fields exist in `PlayerControlState`; while airborne, `setWalkDirection()` is called with `airborneDirection * airborneSpeed * tpf`; `tpf` is applied per-frame (REQ-009-09)
- [ ] **AC-03**: Pressing L-Shift while airborne does not change the airborne speed; the sprint modifier applies only after the player lands and is grounded (REQ-009-10)
- [ ] **AC-04**: `PlayerControlState` does not declare a `boolean isAirborne` field; it queries `characterControl.isOnGround()` each frame in `update()` (REQ-009-11)
- [ ] **AC-05**: Pressing spacebar while `isOnGround()` returns false does not trigger a second jump; this prevents double-jumping (REQ-009-14)
- [ ] **AC-06**: Structural tests verify: `airborneDirection` and `airborneSpeed` fields exist; no `isAirborne` boolean field; `isOnGround()` is referenced in update logic (per KL-005)
- [ ] **AC-07**: DEV has run the application to verify: mid-air WASD has no effect, airborne direction is preserved from jump moment, sprint/sneak only applies after landing, no double-jump (per KL-015)

## Technical Notes

- Per ADR-007 Decision 1: Use `BetterCharacterControl.isOnGround()` as the authoritative grounded/airborne signal. Query it each frame in `update()`. No manual airborne state tracking. The state machine is implicit: `if (isOnGround()) { groundedBehavior(); } else { airborneBehavior(); }`.
- Per ADR-007 Decision 3: Store direction (normalized `Vector3f`) and speed (`float`) separately at jump moment. This prevents the `tpf` double-scaling bug that occurs with baked velocity vectors. `tpf` is applied exactly once at the point of use: `airborneDirection.mult(airborneSpeed * tpf)`.
- Per ADR-007 Decision 4: Sprint/sneak booleans track key state even while airborne (input layer is physics-state-agnostic), but target speed computation only occurs in the grounded code path. Pressing sprint before landing means the player accelerates toward sprint speed upon landing.
- The transition from grounded to airborne is detected by `isOnGround()` returning false. At that moment, capture the current walk direction (normalized) and `currentSpeed`. While airborne, replay these values each frame.
- Per KL-018: Always multiply by `tpf` when calling `setWalkDirection()`.
- `BetterCharacterControl.jump()` may internally check `isOnGround()`, but the guard should be explicit in our code (REQ-009-14) for clarity and defensive coding.

## Dependencies

- TICKET-009-01 (base speed and sprint/sneak processing — airborne lockout needs to know about sprint/sneak state)
- TICKET-009-02 (acceleration system — airborne preservation needs `currentSpeed` to exist)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New movement state machine (grounded/airborne), airborne velocity capture, physics API usage pattern
- **SA guidance**: ADR-007 covers all decisions. Use `isOnGround()` (Decision 1), separate direction+speed storage (Decision 3), sprint/sneak tracked but not applied while airborne (Decision 4). No manual `isAirborne` boolean. Jump guard explicit even if `BetterCharacterControl.jump()` handles it internally.
- **SA consulted during implementation**: No — implementation followed ADR-007 decisions directly, no new patterns or libraries introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-009-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-009`
- **Ticket branch**: `ticket/EPIC-009-03`
- **Commit prefix**: `[TICKET-009-03]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- ADR-007's decision to use `isOnGround()` as the authoritative signal made the grounded/airborne branching trivially simple — a single `if/else` in `update()` with no state machine boilerplate.
- Separating direction (Vector3f) and speed (float) per ADR-007 Decision 3 made the airborne path clean: `airborneDirection.mult(airborneSpeed * tpf)` — no risk of tpf double-scaling.
- The `wasOnGround` transition detector pattern is minimal (one boolean, updated once per frame) and correctly captures both jump transitions and falling-off-ledge transitions without any special-case logic.
- Building on TICKET-009-01 (sprint/sneak) and TICKET-009-02 (acceleration) made this ticket straightforward — `currentSpeed` and `lastDirection` were already there, so velocity capture was just `airborneDirection.set(lastDirection); airborneSpeed = currentSpeed;`.

### What didn't work / surprised me

- Nothing unexpected — the ticket was well-scoped by the dependencies on TICKET-009-01 and TICKET-009-02 which provided all the groundwork.

### For future reference

- The `wasOnGround` field is NOT a manual `isAirborne` boolean — it is a single-frame transition detector that is updated at the end of each `update()` frame. This distinction matters because it detects the *moment* of leaving the ground (for velocity capture), not the ongoing airborne state (which is `!isOnGround()`).
- Sprint/sneak booleans are still tracked by `onAction()` while airborne (input layer is physics-agnostic), but target speed computation is gated inside the `if (onGround)` branch. If the player holds sprint before landing, acceleration toward sprint speed begins immediately upon landing — no explicit "on-land" event needed.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-007 — grounded/airborne state machine, velocity preservation, isOnGround() usage)
