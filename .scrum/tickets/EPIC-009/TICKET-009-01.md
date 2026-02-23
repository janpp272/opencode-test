# TICKET-009-01: Base Speed, Sprint/Sneak Input Mappings and Processing

## Epic: EPIC-009
## Stakeholder Request: Base speed 2 units/sec, sprint with L-Shift (1.3×), sneak with L-Control (0.5×)
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-004-01

## Traceability

- **Stakeholder request**: Right now the player moves way too slow. Base speed of 2 units per second. Sprinting with L-Shift multiplies speed with 1.3, sneaking with L-Control with 0.5. (from EPIC-009 > Stakeholder Request)
- **Epic**: [EPIC-009](../../epics/EPIC-009.md)
- **Requirements addressed**: REQ-009-01, REQ-009-02, REQ-009-03, REQ-009-04, REQ-009-12, REQ-009-13
- **Branch**: `ticket/EPIC-009-01` from `epic/EPIC-009`

## Description

Correct the base movement speed from 60.0f to 2.0f and implement sprint/sneak movement modes. This ticket covers the foundational speed constants and sprint/sneak input processing:

1. **Base speed correction**: Change `MOVE_SPEED` from 60.0f to 2.0f in `PlayerControlState`.
2. **Sprint/sneak input mappings**: Declare `MAPPING_SPRINT` (L-Shift) and `MAPPING_SNEAK` (L-Ctrl) in `PlayerInputState`, add to `ALL_MAPPINGS`, register `KeyTrigger` bindings in `initialize()`, clean up in `cleanup()`.
3. **Sprint/sneak boolean state**: Track `sprint` and `sneak` key state in `PlayerInputState` via the existing `ActionListener` pattern.
4. **Sprint/sneak processing**: In `PlayerControlState`, read sprint/sneak state from `PlayerInputState` and compute target speed: sprint priority over sneak when both held, per ADR-007 Decision 4/5.
5. **Named constants**: All new constants (`MOVE_SPEED`, `SPRINT_MULTIPLIER`, `SNEAK_MULTIPLIER`) as `public static final float` in `PlayerControlState`.

Per KL-003, input declarations and their processing are merged into a single ticket because input mappings without listeners produce no observable behavior — they are not independently testable.

### Files to modify:
- Modify: `src/main/java/com/fps/player/PlayerInputState.java` (add sprint/sneak mappings and boolean state)
- Modify: `src/main/java/com/fps/player/PlayerControlState.java` (change MOVE_SPEED, add SPRINT_MULTIPLIER/SNEAK_MULTIPLIER, compute target speed)
- Create: `src/test/java/com/fps/player/SprintSneakTest.java` (structural/reflective tests)

## Acceptance Criteria

- [ ] **AC-01**: `PlayerControlState.MOVE_SPEED` equals `2.0f` (REQ-009-01)
- [ ] **AC-02**: `MAPPING_SPRINT` is declared in `PlayerInputState` mapped to `KeyInput.KEY_LSHIFT`; holding L-Shift while walking results in movement at 2.6 units/sec; releasing L-Shift returns to 2.0 units/sec (REQ-009-02)
- [ ] **AC-03**: `MAPPING_SNEAK` is declared in `PlayerInputState` mapped to `KeyInput.KEY_LCONTROL`; holding L-Ctrl while walking results in movement at 1.0 units/sec; releasing L-Ctrl returns to 2.0 units/sec (REQ-009-03)
- [ ] **AC-04**: Holding both L-Shift and L-Ctrl results in sprint speed (2.6 units/sec), not sneak speed — sprint takes priority (REQ-009-04)
- [ ] **AC-05**: `MOVE_SPEED`, `SPRINT_MULTIPLIER`, `SNEAK_MULTIPLIER` are all `public static final float` fields in `PlayerControlState` (REQ-009-12)
- [ ] **AC-06**: `MAPPING_SPRINT` and `MAPPING_SNEAK` are `public static final String` fields in `PlayerInputState`; both appear in `ALL_MAPPINGS`; both have `KeyTrigger` bindings registered in `initialize()`; both are cleaned up in `cleanup()` (REQ-009-13)
- [ ] **AC-07**: Structural tests verify field declarations, constant values, mapping registrations, and sprint priority over sneak (per KL-005)
- [ ] **AC-08**: DEV has run the application to verify sprint/sneak speed changes work correctly (per KL-015)

## Technical Notes

- Per ADR-007 Decision 4: Sprint/sneak are target speed multipliers. `PlayerInputState` tracks boolean key state, `PlayerControlState` reads it each frame.
- Per ADR-007 Decision 5: Sprint priority over sneak — `if (sprint) targetSpeed = MOVE_SPEED * SPRINT_MULTIPLIER; else if (sneak) targetSpeed = MOVE_SPEED * SNEAK_MULTIPLIER; else targetSpeed = MOVE_SPEED`.
- Sprint/sneak boolean state should be tracked even while airborne (input layer is physics-state-agnostic), but target speed computation is only applied when grounded. This ticket only implements the grounded path; the airborne lockout is in TICKET-009-03.
- Follow the existing input ownership pattern: `PlayerInputState` owns mapping declaration, `PlayerControlState` reads state (ADR-006 convention, KL-010).
- Note: Until TICKET-009-02 (acceleration) is implemented, speed changes between modes will be instant. That is acceptable — TICKET-009-02 adds the smooth transitions.

## Dependencies

- None — this is the foundational ticket for EPIC-009.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Modification of two AppStates, new input mappings, new movement mode logic
- **SA guidance**: ADR-007 covers the full architectural guidance. Sprint/sneak mappings in `PlayerInputState`, processing in `PlayerControlState` — follows existing input ownership pattern (ADR-006). Sprint priority over sneak per ADR-007 Decision 5. All constants as `public static final float`.
- **SA consulted during implementation**: No — implementation followed ADR-007 guidance exactly, no new libraries or structural changes needed.

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-009-01]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-009`
- **Ticket branch**: `ticket/EPIC-009-01`
- **Commit prefix**: `[TICKET-009-01]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- ADR-007 provided clear, unambiguous guidance — the sprint priority rule (`if sprint → else if sneak → else walk`) and the input ownership pattern (mappings in `PlayerInputState`, processing in `PlayerControlState`) mapped directly to code with no interpretation needed.
- The existing `ActionListener` pattern in `PlayerControlState` made adding sprint/sneak tracking trivial — just two new `case` clauses in the existing `switch`.
- Structural/reflective tests (KL-005) cover all acceptance criteria without needing a display context. Source-level tests (reading source code with `Files.readString`) effectively verify structural patterns like sprint-before-sneak priority ordering.

### What didn't work / surprised me

- The existing `PlayerInputStateTest` had a hardcoded count test (`allMappingsContainsAllNineMappings`) that needed updating when we added sprint/sneak to `ALL_MAPPINGS`. This is fragile — count-based tests break on any mapping addition. The set-membership tests are more robust.

### For future reference

- Speed changes between walk/sprint/sneak are instant in this ticket (no acceleration ramp). This is explicitly acceptable per the ticket description — TICKET-009-02 adds smooth transitions via the acceleration/deceleration system. The `targetSpeed` variable is already structured to plug directly into the acceleration model.
- The `cleanup()` method in `PlayerInputState` iterates `ALL_MAPPINGS` to remove all mappings. Since sprint/sneak were added to `ALL_MAPPINGS`, they're automatically cleaned up — no separate cleanup code needed. This pattern scales well.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-007 — movement state machine architecture, input ownership, sprint/sneak priority)
