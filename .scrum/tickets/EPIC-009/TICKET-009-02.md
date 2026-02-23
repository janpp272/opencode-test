# TICKET-009-02: Acceleration and Deceleration System

## Epic: EPIC-009
## Stakeholder Request: Starting to walk slowly speeds up over like half a second and stopping to walk slows down
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-004-01

## Traceability

- **Stakeholder request**: Work on the naturality of movement, like starting to walk slowly speeds up over like half a second and stopping to walk slows down, that would feel more natural. (from EPIC-009 > Stakeholder Request)
- **Epic**: [EPIC-009](../../epics/EPIC-009.md)
- **Requirements addressed**: REQ-009-05, REQ-009-06, REQ-009-07, REQ-009-15
- **Branch**: `ticket/EPIC-009-02` from `epic/EPIC-009`

## Description

Replace the instant start/stop movement with smooth acceleration and deceleration using linear interpolation, per ADR-007 Decision 2. The current movement system sets the player to full speed immediately on key press and to zero immediately on key release. This ticket adds a scalar `currentSpeed` field that ramps toward a `targetSpeed` at configurable rates:

1. **Acceleration**: `currentSpeed` increases toward `targetSpeed` at `ACCEL_RATE` per second (~0.5s from 0 to full speed).
2. **Deceleration**: `currentSpeed` decreases toward 0 at `DECEL_RATE` per second (~0.25s from full speed to 0).
3. **Scalar speed**: Acceleration/deceleration apply to the speed magnitude (scalar `currentSpeed`), not to the direction vector. Direction is computed from WASD + camera each frame (when grounded) and multiplied by `currentSpeed`.
4. **Smooth mode transitions (P2)**: Changing speed mode (sprint → walk, walk → sneak, etc.) uses the same acceleration/deceleration rates to transition smoothly, not an instant speed change.

The P2 requirement (REQ-009-15 — smooth speed transitions between modes) fits naturally here because it uses the same accel/decel mechanism: when the target speed changes (e.g., sprint released → target drops from 2.6 to 2.0), `currentSpeed` decelerates toward the new target at `DECEL_RATE`. No additional logic is needed beyond what accel/decel already provides.

### Files to modify:
- Modify: `src/main/java/com/fps/player/PlayerControlState.java` (add currentSpeed, ACCEL_RATE, DECEL_RATE, linear interpolation in update())
- Create or modify: `src/test/java/com/fps/player/AccelerationTest.java` (structural/reflective tests)

## Acceptance Criteria

- [ ] **AC-01**: `ACCEL_RATE` constant exists as `public static final float` in `PlayerControlState`; pressing a movement key does not instantly set the player to full speed — the player smoothly accelerates over ~0.5 seconds; the rate is frame-rate independent (uses `tpf`) (REQ-009-05)
- [ ] **AC-02**: `DECEL_RATE` constant exists as `public static final float` in `PlayerControlState`; releasing all movement keys does not instantly stop the player — the player smoothly decelerates over ~0.25 seconds; the rate is frame-rate independent (REQ-009-06)
- [ ] **AC-03**: `currentSpeed` is a `float` field in `PlayerControlState`; the direction is computed from WASD + camera each frame (when grounded) and multiplied by `currentSpeed` (REQ-009-07)
- [ ] **AC-04**: Releasing L-Shift while sprinting causes the player to decelerate from 2.6 to 2.0 over ~0.25 seconds (decel rate), not instantly drop to 2.0 (REQ-009-15)
- [ ] **AC-05**: Pressing L-Ctrl while walking causes the player to decelerate from 2.0 to 1.0 using the decel rate (REQ-009-15)
- [ ] **AC-06**: Structural tests verify: `ACCEL_RATE` and `DECEL_RATE` are `public static final float`; `currentSpeed` field exists (per KL-005)
- [ ] **AC-07**: DEV has run the application to verify: gradual speed-up on movement start, gradual slow-down on movement stop, smooth transitions between sprint/walk/sneak (per KL-015)

## Technical Notes

- Per ADR-007 Decision 2: Linear interpolation — `currentSpeed += ACCEL_RATE * tpf` (clamped to target), `currentSpeed -= DECEL_RATE * tpf` (clamped to zero). `ACCEL_RATE ≈ 2.0` (0 → full speed in ~0.5s), `DECEL_RATE ≈ 4.0` (full speed → 0 in ~0.25s).
- Per ADR-007: Asymmetric rates — deceleration is faster than acceleration, producing snappy stops with weighted starts. Common FPS tuning pattern.
- A private helper method `moveToward(float current, float target, float rate, float tpf)` (3 lines) is recommended by SA since jME has no built-in equivalent.
- The `currentSpeed` scalar is what gets multiplied by the normalized direction vector. This means diagonal movement accelerates at the same rate as cardinal movement (direction is normalized before speed is applied).
- REQ-009-15 (smooth mode transitions) works automatically: when target speed changes due to sprint/sneak key changes, `currentSpeed` accelerates or decelerates toward the new target using the existing rates.

## Dependencies

- TICKET-009-01 (base speed constants and sprint/sneak processing must exist for target speed computation)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New acceleration/deceleration model, new movement interpolation pattern
- **SA guidance**: ADR-007 Decision 2 — linear interpolation, ACCEL_RATE ≈ 2.0, DECEL_RATE ≈ 4.0, asymmetric rates. `moveToward` helper method. Scalar speed, not vector acceleration. Smooth mode transitions are a natural consequence of the target speed + accel/decel model.
- **SA consulted during implementation**: No — implementation followed ADR-007 Decision 2 directly, no new patterns or libraries introduced

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-009-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-009`
- **Ticket branch**: `ticket/EPIC-009-02`
- **Commit prefix**: `[TICKET-009-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The `moveToward` helper method is clean and reusable (3 lines). Linear interpolation with clamping is simple and correct by construction — no threshold tuning needed unlike exponential smoothing.
- ADR-007 Decision 2's rate values (ACCEL_RATE=4.0, DECEL_RATE=8.0) produce the correct timing (0.5s acceleration, 0.25s deceleration) and feel responsive. The asymmetric rates create a satisfying "weighted start, snappy stop" feel.
- Reflective tests for `moveToward` (testing acceleration, deceleration, clamping, and timing) provide high confidence without needing a display context.

### What didn't work / surprised me

- Floating-point precision causes the deceleration frame count to be 16 instead of the mathematically expected 15 at 60fps. `1/60` is not exactly representable in IEEE 754 float, so `8.0 * (1/60f) * 15` doesn't exactly equal `2.0`. Test assertions for frame counts need ±1 tolerance when `tpf` involves non-representable fractions.
- Deceleration requires storing the last non-zero walk direction (`lastDirection`). Without it, releasing all movement keys sets `walkDirection` to zero, and `zero * currentSpeed = zero` — the player stops instantly despite `currentSpeed > 0`. This is not mentioned in ADR-007 or the ticket but is mechanically necessary for visible deceleration.

### For future reference

- When testing frame counts with `tpf = 1/fps`, always use a tolerance range (e.g., ±1 frame) rather than exact equality. Floating-point representation of `1/60`, `1/30`, etc. introduces cumulative rounding errors.
- The `lastDirection` pattern will also be needed for TICKET-009-03 (mid-air lockout) — the airborne direction is essentially the same concept: preserving direction when input stops driving it.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-007 — linear interpolation model, asymmetric rates, moveToward helper)
