# EPIC-009: Movement Mechanics Enhancement

## Status: `accepted`

## Stakeholder Request

> Right now the player moves way too slow. The field is 60 units long and wide, let's go for a base speed of 2 units per second, that would probably feel more natural. I want to extend movement to sprinting with L-Shift and sneaking with L-Control, sprinting multiplies speed with 1.3, sneaking with 0.5. Also work on the naturality of movement, like starting to walk slowly speeds up over like half a second and stopping to walk slows down, that would feel more natural. If the player jumps he cannot affect the normal physical forces that would determine the flight and landing, so no movement or acceleration/deceleration mid-air.

## Epic Summary

Overhaul the player movement system in `PlayerControlState` to support three movement modes (walk, sprint, sneak), smooth acceleration/deceleration, and realistic mid-air physics. The current constant-velocity instant-response movement is replaced with a two-state movement model (grounded vs. airborne): on the ground, the player accelerates and decelerates smoothly with configurable rates, and speed is modified by sprint/sneak input; in the air, the player follows a ballistic arc with no input influence. Base speed is corrected from the current 60 units/sec to 2 units/sec.

## Business Value

The current movement feels robotic — instant start, instant stop, constant speed. Real FPS games have nuanced movement that rewards player skill: sprint for closing distance, sneak for stealth approaches, and momentum-based movement that adds weight and physicality. The mid-air lockout prevents unrealistic air strafing. Together, these changes transform movement from a binary on/off system into a core gameplay mechanic with tactical depth. Sprint/sneak speed modifiers also create the foundation for future mechanics like stamina systems, footstep audio (loud vs. quiet), and movement-based accuracy penalties.

## Requirements

### Must Have (P1)

- [x] **REQ-009-01**: Base movement speed is 2.0 units per second (`MOVE_SPEED = 2.0f`)
  - **Test**: `PlayerControlState.MOVE_SPEED` equals `2.0f`; with no sprint or sneak active, the player moves at 2.0 units/sec

- [x] **REQ-009-02**: Sprint mode activated by holding Left Shift, multiplying speed by 1.3× (`SPRINT_MULTIPLIER = 1.3f`)
  - **Test**: `MAPPING_SPRINT` is declared in `PlayerInputState` mapped to `KeyInput.KEY_LSHIFT`; holding L-Shift while walking results in movement at 2.6 units/sec; releasing L-Shift returns to 2.0 units/sec

- [x] **REQ-009-03**: Sneak mode activated by holding Left Control, multiplying speed by 0.5× (`SNEAK_MULTIPLIER = 0.5f`)
  - **Test**: `MAPPING_SNEAK` is declared in `PlayerInputState` mapped to `KeyInput.KEY_LCONTROL`; holding L-Ctrl while walking results in movement at 1.0 units/sec; releasing L-Ctrl returns to 2.0 units/sec

- [x] **REQ-009-04**: Sprint takes priority over sneak when both keys are held simultaneously
  - **Test**: Holding both L-Shift and L-Ctrl results in sprint speed (2.6 units/sec), not sneak speed

- [x] **REQ-009-05**: Movement acceleration — the player ramps from 0 to full speed over approximately 0.5 seconds using linear interpolation
  - **Test**: `ACCEL_RATE` constant exists; pressing a movement key does not instantly set the player to full speed — the player smoothly accelerates over ~0.5 seconds; the rate is frame-rate independent (uses `tpf`)

- [x] **REQ-009-06**: Movement deceleration — the player ramps from full speed to 0 over approximately 0.25 seconds using linear interpolation
  - **Test**: `DECEL_RATE` constant exists; releasing all movement keys does not instantly stop the player — the player smoothly decelerates over ~0.25 seconds; the rate is frame-rate independent

- [x] **REQ-009-07**: Acceleration and deceleration apply to the speed magnitude (scalar), not to the direction vector
  - **Test**: `currentSpeed` is a float field in `PlayerControlState`; the direction is computed from WASD + camera each frame (when grounded) and multiplied by `currentSpeed`

- [x] **REQ-009-08**: Mid-air movement lockout — when the player is airborne, WASD input does not affect movement direction or speed
  - **Test**: After jumping, pressing/releasing WASD keys has no effect on the player's trajectory; the player follows a ballistic arc determined by velocity at the moment of the jump

- [x] **REQ-009-09**: Mid-air velocity preservation — at the moment of leaving the ground, the player's movement direction (normalized) and speed are stored and replayed each frame while airborne
  - **Test**: `airborneDirection` and `airborneSpeed` fields exist in `PlayerControlState`; while airborne, `setWalkDirection()` is called with `airborneDirection * airborneSpeed * tpf`; `tpf` is applied per-frame (not baked from the jump frame)

- [x] **REQ-009-10**: Sprint and sneak state changes are ignored while airborne — the key state is tracked but not applied to speed until the player lands
  - **Test**: Pressing L-Shift while airborne does not change the airborne speed; the sprint modifier applies only after the player lands and is grounded

- [x] **REQ-009-11**: `BetterCharacterControl.isOnGround()` is used as the authoritative grounded/airborne signal — no manual airborne state tracking
  - **Test**: `PlayerControlState` does not declare a `boolean isAirborne` field; it queries `characterControl.isOnGround()` each frame in `update()`

- [x] **REQ-009-12**: All new movement constants are `public static final` named constants in `PlayerControlState`
  - **Test**: `MOVE_SPEED`, `SPRINT_MULTIPLIER`, `SNEAK_MULTIPLIER`, `ACCEL_RATE`, `DECEL_RATE` are all `public static final float` fields

- [x] **REQ-009-13**: Sprint and sneak input mappings are declared in `PlayerInputState` and added to `ALL_MAPPINGS`
  - **Test**: `MAPPING_SPRINT` and `MAPPING_SNEAK` are `public static final String` fields in `PlayerInputState`; both appear in the `ALL_MAPPINGS` array; both have `KeyTrigger` bindings registered in `initialize()`; both are cleaned up in `cleanup()`

- [x] **REQ-009-14**: Jump is only allowed when grounded — pressing spacebar while airborne has no effect
  - **Test**: Pressing spacebar while `isOnGround()` returns false does not trigger a second jump; this prevents double-jumping (Note: this may already be handled by `BetterCharacterControl.jump()` internally, but the guard should be explicit in our code)

### Should Have (P2)

- [x] **REQ-009-15**: Speed transitions between sprint/walk/sneak are smooth — changing speed mode while walking uses the acceleration/deceleration rates to transition, not an instant speed change
  - **Test**: Releasing L-Shift while sprinting causes the player to decelerate from 2.6 to 2.0 over ~0.25 seconds (decel rate), not instantly drop to 2.0; pressing L-Ctrl while walking causes the player to decelerate from 2.0 to 1.0 using the decel rate

### Could Have (P3)

_None for this epic._

### Won't Have (this iteration)

- Stamina system for sprint — future PI
- Footstep audio (sprint vs. sneak volume) — future PI
- Movement-based weapon accuracy penalties — future PI
- Air strafing (intentionally excluded — stakeholder wants realistic ballistic arc)
- Crouch/slide mechanics — future PI
- Head bob animation — future PI
- Double jump — explicitly prevented

## Scope Boundaries

### In Scope

- `MOVE_SPEED` change from 60.0f to 2.0f
- Sprint input (L-Shift) and sneak input (L-Ctrl) mappings in `PlayerInputState`
- Sprint/sneak processing in `PlayerControlState`
- Linear acceleration/deceleration with configurable rates
- Mid-air movement lockout with direction+speed preservation
- All constants as named `public static final` fields
- Explicit grounded check before jump

### Out of Scope

- Inventory system changes — EPIC-006 (complete)
- Weapon system changes — EPIC-007 (complete)
- HUD changes — EPIC-008 (complete), no movement HUD needed
- Debug visualization — EPIC-010
- Audio feedback for movement modes — future PI
- Any other AppState modifications

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| PI-001 + PI-002 | blocks this epic | Core application, player states, physics must exist | resolved |
| EPIC-010 | independent | Debug toggle is unrelated — no code dependency | N/A |

### External Dependencies

- None — uses existing jME and jme3-jbullet APIs

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends linear interpolation over exponential smoothing for acceleration/deceleration — predictable timing, simpler implementation, natural asymmetric rates.
- SA recommends storing direction (normalized) and speed (scalar) separately at jump moment, not the baked walk vector — ensures correct `tpf` scaling during airborne frames.
- SA recommends querying `isOnGround()` directly each frame — no manual airborne state boolean. `BetterCharacterControl.isOnGround()` is reliable with `jme3-jbullet`.
- SA recommends letting sprint/sneak booleans track key state even during airborne, but only applying them to target speed when grounded. This means holding sprint before landing results in immediate sprint on landing.
- SA will create ADR-007 for the movement state machine pattern (acceleration + airborne behavior).
- No `moveToward` utility exists in jME — implement as a private helper method (3 lines).

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New capability (acceleration/deceleration model, mid-air lockout, movement state machine), significant modification to existing AppState (`PlayerControlState`)
- **SA assessment**: Feasible and well-scoped. All changes fit within `com.fps.player` package — no new packages or AppStates needed. SA recommends: (1) linear interpolation for acceleration with separate accel/decel rates; (2) store direction+speed at jump, replay with per-frame tpf; (3) use `isOnGround()` directly — reliable with jme3-jbullet; (4) sprint/sneak mappings in `PlayerInputState`, processing in `PlayerControlState` — follows existing convention; (5) sprint priority over sneak when both held; (6) ADR-007 warranted for the movement state machine pattern. SA will create ADR-007.
- **Resulting changes**: Added REQ-009-07 (scalar acceleration, not vector) based on SA's implementation guidance. Added REQ-009-11 (no manual airborne boolean) based on SA's recommendation to trust `isOnGround()`. Added REQ-009-14 (explicit grounded check before jump) as defensive coding. Added REQ-009-15 (smooth speed mode transitions) as P2 based on SA's note about sprint→walk deceleration feel.

## PO Acceptance Record

- **Accepted / Rejected**: accepted
- **Date**: 2026-02-23
- **Notes**: All 14 P1 and 1 P2 requirements verified against implementation. Base speed corrected to 2.0f (REQ-009-01). Sprint (L-Shift, 1.3x) and sneak (L-Ctrl, 0.5x) modes implemented with sprint priority (REQ-009-02 through REQ-009-04). Linear acceleration (~0.5s) and deceleration (~0.25s) via scalar currentSpeed with frame-rate-independent tpf scaling (REQ-009-05 through REQ-009-07). Mid-air lockout preserves velocity at jump moment using airborneDirection/airborneSpeed fields, with isOnGround() as sole authority and no manual isAirborne boolean (REQ-009-08 through REQ-009-11). All constants are public static final (REQ-009-12). Sprint/sneak mappings properly declared in PlayerInputState with ALL_MAPPINGS, KeyTrigger bindings, and cleanup (REQ-009-13). Explicit grounded guard on jump prevents double-jump (REQ-009-14). Smooth speed mode transitions handled via moveToward helper (REQ-009-15). Implementation matches stakeholder request for natural movement feel.
- **If rejected**: _N/A_
- **Rejection cycle count**: 0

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
**Consulted**: SA (movement state machine architecture, acceleration model, airborne behavior, input ownership)
