# TICKET-015-07: Death Screen Buttons — Restart, Return to Menu, Quit to Desktop

## Epic: EPIC-015
## Stakeholder Request: Death screen with Restart, Return to Main Menu, and Quit to Desktop buttons
## Status: `review`
## Story Points: 2
## Assigned To: DEV
## Sprint: SPRINT-008-02

## Traceability

- **Stakeholder request**: The "You Died" screen needs "Restart", "Return to Main Menu", and "Quit to Desktop" buttons
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-20, REQ-015-21, REQ-015-22, REQ-015-23
- **Branch**: `ticket/EPIC-015-07` from `epic/EPIC-015`

## Description

Enhance the existing death overlay in `HudState` with three clickable buttons that appear when the player dies. Currently, the death screen shows "You Died" text. This ticket adds:

1. **"Restart" button** — calls GameManager to reset and start a fresh game (full game state reset, then transition to PLAYING)
2. **"Return to Main Menu" button** — calls GameManager to transition to MAIN_MENU
3. **"Quit to Desktop" button** — calls `app.stop()`

The buttons should:
- Use `MenuButton` instances created in HudState
- Only be visible when the player is dead (same condition as the "You Died" text)
- Be positioned below the "You Died" message
- Support hover effects

HudState needs to register a mouse click listener for these buttons, active only when the player is dead.

## Acceptance Criteria

- [ ] **AC-01**: HudState creates three `MenuButton` instances for the death overlay: "Restart", "Return to Main Menu", "Quit to Desktop"
- [ ] **AC-02**: Buttons appear only when the player is dead (CullHint.Always when alive, CullHint.Inherit when dead)
- [ ] **AC-03**: Clicking "Restart" calls GameManager to reset and start a fresh game — player respawns with full health
- [ ] **AC-04**: Clicking "Return to Main Menu" calls GameManager to transition to MAIN_MENU
- [ ] **AC-05**: Clicking "Quit to Desktop" calls `app.stop()`
- [ ] **AC-06**: Buttons are positioned below the "You Died" text, centered on screen
- [ ] **AC-07**: Buttons support hover effects from MenuButton
- [ ] **AC-08**: Mouse click listener in HudState only processes death buttons when player is dead
- [ ] **AC-09**: Structural tests verify button creation in HudState, method calls to GameManager
- [ ] **AC-10**: `./gradlew check` passes and death screen buttons work: die → click Restart → fresh game

## Technical Notes

- Buttons are created in HudState.initialize() but hidden (CullHint.Always) initially
- In HudState.update(), when player dies, show buttons (same trigger as death message)
- HudState already checks `!playerHealthState.isAlive()` — extend this block to also show/enable buttons
- Mouse click listener: register in initialize(), check `isClicked()` on each button, but only process when player is dead
- cleanup() must remove buttons from guiNode and deregister click listener
- SA says: buttons in HudState, NOT a new AppState — extends existing death overlay

## Dependencies

- TICKET-015-01 (GameManager — state transitions)
- TICKET-015-02 (MenuButton — reusable buttons)
- TICKET-015-05 (Game Reset — restart mechanism)

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: Extending existing AppState vs new AppState for death screen
- **SA guidance**: Buttons in HudState — extend existing death overlay, don't create a new AppState. Death already freezes gameplay. Keep it in HudState for cohesion.
- **SA consulted during implementation**: No additional consultation needed — followed existing SA guidance (buttons in HudState, not a new AppState). Used established MenuButton + click listener pattern from MainMenuState/PauseMenuState.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-015-07]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-07`
- **Commit prefix**: `[TICKET-015-07]`

## Re-estimation

- **Original estimate**: 2 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The MenuButton + ActionListener pattern from MainMenuState/PauseMenuState transferred cleanly to HudState. Creating three buttons followed the exact same constructor/attachTo/isClicked/updateHover pattern.
- Using `onDisable()` to detect the DEAD state and show death buttons was a clean solution to the timing problem where HudState gets disabled before `update()` can show the buttons.
- The `returnToMainMenu()` + `startGame()` sequence for restart leverages existing GameManager reset infrastructure from TICKET-015-05 — no new methods needed.

### What didn't work / surprised me

- HudState is a gameplay AppState that gets disabled in the DEAD state (GameManager disables all gameplay states). This means `update()` doesn't run when the player is dead, so the original ticket assumption of showing buttons in `update()` wouldn't work. Had to use `onDisable()` to detect DEAD state and show the death overlay there instead.
- The existing `deathMessage` visibility code in `update()` (setting CullHint.Inherit when `!isAlive()`) has the same timing issue — it may not execute because HudState is disabled in the same frame the player dies. The `onDisable()` approach fixes this for both the message and buttons.

### What didn't work / surprised me

- _merged with above_

### For future reference

- When a gameplay AppState needs to react to the DEAD state, `onDisable()` is the right place to detect it (check `gameManager.getCurrentState() == GameState.DEAD`) since `update()` won't run after the state is disabled.
- The `deathButtonsVisible` flag gates click processing in the ActionListener, which continues to fire even when the AppState is disabled (because it's registered with InputManager, not tied to enabled state).
- Hover effects can be updated in the click listener callback as a fallback when `update()` is not running. Not ideal for smooth hover feedback but functional for the death screen use case.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation)
