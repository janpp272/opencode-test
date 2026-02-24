# TICKET-015-04: PauseMenuState — ESC Toggle, Resume, Quit to Menu, Quit to Desktop

## Epic: EPIC-015
## Stakeholder Request: ESC opens pause menu that freezes game; resume, quit to menu, quit to desktop
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-008-01

## Traceability

- **Stakeholder request**: Make the game interruptible with ESC — pause menu offers Resume, Quit to Main Menu, Quit to Desktop
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-11, REQ-015-12, REQ-015-13, REQ-015-14, REQ-015-15
- **Branch**: `ticket/EPIC-015-04` from `epic/EPIC-015`

## Description

Create a `PauseMenuState` AppState in `com.fps.menu` that provides an ESC-key-driven pause menu during gameplay.

Key behaviors:
1. **ESC during PLAYING** — transitions to PAUSED: game freezes (all gameplay AppStates disabled via GameManager), pause menu appears, cursor becomes visible
2. **ESC during PAUSED** — transitions back to PLAYING: game unfreezes, pause menu disappears, cursor hidden
3. **"Resume" button** — same as ESC during PAUSED
4. **"Quit to Main Menu" button** — transitions to MAIN_MENU, tears down all gameplay state (handled by GameManager)
5. **"Quit to Desktop" button** — calls `app.stop()`

The default jME ESC mapping was already deleted in TICKET-015-01. PauseMenuState registers its own ESC key mapping.

PauseMenuState should be always-attached (registered in Main.java) but its UI elements only appear when the state is PAUSED. It listens for ESC key events and delegates state transitions to GameManager.

## Acceptance Criteria

- [ ] **AC-01**: `PauseMenuState` class exists in `com.fps.menu`, extends `BaseAppState`
- [ ] **AC-02**: PauseMenuState registers an ESC key mapping (KeyInput.KEY_ESCAPE)
- [ ] **AC-03**: Pressing ESC during PLAYING state calls `GameManager.requestState(PAUSED)` — game freezes, pause menu appears, cursor visible
- [ ] **AC-04**: Pressing ESC during PAUSED state calls `GameManager.requestState(PLAYING)` — game unfreezes, pause menu disappears, cursor hidden
- [ ] **AC-05**: Three `MenuButton` instances: "Resume", "Quit to Main Menu", "Quit to Desktop"
- [ ] **AC-06**: "Resume" click transitions to PLAYING (same as ESC during PAUSED)
- [ ] **AC-07**: "Quit to Main Menu" click calls GameManager to transition to MAIN_MENU — gameplay state torn down
- [ ] **AC-08**: "Quit to Desktop" click calls `app.stop()`
- [ ] **AC-09**: PauseMenuState is registered in Main.java after GameManager
- [ ] **AC-10**: Structural tests verify class existence, ESC mapping registration, button creation
- [ ] **AC-11**: `./gradlew check` passes and pause menu functions correctly in-game

## Technical Notes

- PauseMenuState registers ESC mapping in `initialize()`, registers as ActionListener
- UI elements (buttons) are created but only attached to guiNode when PAUSED, detached when not PAUSED
- GameManager handles the actual enable/disable of gameplay AppStates — PauseMenuState just calls `requestState()`
- Mouse click listener needed for buttons (same pattern as MainMenuState)
- Hover effects in `update()` using cursor position
- cleanup() must deregister ESC mapping and remove all UI elements

## Dependencies

- TICKET-015-01 (GameManager + GameState — state transition infrastructure)
- TICKET-015-02 (MenuButton — reusable button component)
- TICKET-015-03 (MainMenuState — needed for "Quit to Main Menu" transition target)

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: ESC key mapping conflict with jME default, input ownership
- **SA guidance**: Delete default ESC mapping first (done in T1). PauseMenuState owns its own ESC mapping. Follows input ownership pattern from PlayerInputState.
- **SA consulted during implementation**: No — implementation followed existing patterns from MainMenuState (T3) and SA guidance from refinement. No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-015-04]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-04`
- **Commit prefix**: `[TICKET-015-04]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- MainMenuState (T3) provided an excellent reference pattern — PauseMenuState follows the same lifecycle, button layout, click handling, and hover update approach almost identically
- Separating UI visibility (show/hide via uiAttached flag) from AppState enable/disable allows PauseMenuState to remain always-enabled while only showing UI when PAUSED
- GameManager's requestState() + returnToMainMenu() abstraction made button handlers trivially simple — PauseMenuState doesn't need to know about gameplay AppState management

### What didn't work / surprised me

- Had to decide between two approaches for UI visibility: (1) using onEnable/onDisable to attach/detach UI, or (2) keeping state always enabled with manual show/hide. Chose approach (2) because the ESC listener needs to be active even when the pause menu is not visible (to detect ESC during PLAYING)

### For future reference

- Always-attached menu states that need to listen for key events regardless of UI visibility should manage UI attachment separately from AppState enable/disable
- The click listener guards with `!uiAttached` instead of `!isEnabled()` since the state stays enabled; this prevents phantom clicks when the menu is hidden

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation)
