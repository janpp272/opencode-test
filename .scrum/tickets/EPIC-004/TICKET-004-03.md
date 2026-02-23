# TICKET-004-03: Jump Mechanic

## Epic: EPIC-004
## Stakeholder Request: The player needs physics-based movement with gravity, collision, and jumping on a map with real obstacles
## Status: `ready`
## Story Points: 2
## Assigned To: DEV
## Sprint: SPRINT-002-02

## Traceability

- **Stakeholder request**: Physics-based movement with gravity, collision, jumping, and real obstacles (from EPIC-004 > Stakeholder Request)
- **Epic**: [EPIC-004](../../epics/EPIC-004.md)
- **Requirements addressed**: REQ-004-05
- **Branch**: `ticket/EPIC-004-03` from `epic/EPIC-004`

## Description

Add a jump mechanic to the physics-based player movement. Pressing spacebar causes the player to jump — rising into the air and falling back to the ground via gravity. Jump is only effective when the player is on the ground (handled internally by `BetterCharacterControl.jump()`). This requires adding a `MAPPING_JUMP` input binding to `PlayerInputState` and handling the jump action in `PlayerControlState`.

This is independently testable (unlike the tightly-coupled movement refactor in TICKET-004-02): once physics movement exists, pressing spacebar produces an immediately observable, verifiable behavior.

## Acceptance Criteria

- [ ] **AC-01**: Pressing spacebar while on the ground causes the player to rise into the air and then fall back to the ground (REQ-004-05)
- [ ] **AC-02**: Pressing spacebar while airborne has no effect — no double-jump (REQ-004-05)
- [ ] **AC-03**: `MAPPING_JUMP` constant is defined in `PlayerInputState` and mapped to spacebar (`KeyTrigger(KeyInput.KEY_SPACE)`)
- [ ] **AC-04**: `MAPPING_JUMP` is added to the `ALL_MAPPINGS` array in `PlayerInputState` so `PlayerControlState`'s listener registration picks it up automatically (SA note)
- [ ] **AC-05**: Jump force is defined as a named constant (not a magic number) per REQ-004-10
- [ ] **AC-06**: Structural tests verify: MAPPING_JUMP constant exists, jump force constant exists, correct key mapping
- [ ] **AC-07**: DEV has run the application to verify jumping works — player visibly rises and falls (per KL-015)

## Technical Notes

- `BetterCharacterControl.jump()` handles ground detection internally — it only applies the jump impulse when the character is on the ground. No custom `isOnGround()` logic is needed.
- Jump force is a parameter of `BetterCharacterControl.setJumpForce(Vector3f)` — the Y component controls jump height. Define as a named constant in `PlayerControlState` alongside other physics constants from TICKET-004-02.
- Input handling: In `PlayerControlState.onAction()`, check for `MAPPING_JUMP` and call `characterControl.jump()` on key press (not release).
- `MAPPING_JUMP` must be added to `ALL_MAPPINGS` in `PlayerInputState` so that the existing listener registration pattern in `PlayerControlState` automatically picks it up.

## Dependencies

- TICKET-004-02 (BetterCharacterControl must exist on the player node; physics movement must be working)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New input mapping, interaction with BetterCharacterControl
- **SA guidance**: BetterCharacterControl.jump() handles ground detection internally — no custom state tracking needed. Add MAPPING_JUMP to ALL_MAPPINGS array. Jump force as named constant. See ADR-004 Decision 2.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-004-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-004`
- **Ticket branch**: `ticket/EPIC-004-03`
- **Commit prefix**: `[TICKET-004-03]`

## Re-estimation

- **Original estimate**: 2 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- BetterCharacterControl.jump() handles ground detection internally, making implementation very simple — no custom isOnGround() logic needed
- Adding MAPPING_JUMP to ALL_MAPPINGS array meant the listener registration in PlayerControlState picked it up automatically with zero changes to the registration code
- The ticket's detailed implementation plan matched reality exactly; no surprises during implementation

### What didn't work / surprised me

- Nothing surprising — this was a clean 2-point ticket with well-defined scope and clear acceptance criteria

### For future reference

- BetterCharacterControl.setJumpForce() takes a Vector3f; the Y component controls jump height. A value of 300f produces a reasonable FPS jump feel with GRAVITY=30f and MASS=80f
- Jump only needs to be triggered on key press (isPressed==true), not release — BetterCharacterControl handles the impulse timing internally

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (jump integration with BetterCharacterControl — ADR-004)
