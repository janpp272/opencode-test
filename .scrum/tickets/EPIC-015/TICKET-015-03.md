# TICKET-015-03: MainMenuState — Start, Settings, Quit

## Epic: EPIC-015
## Stakeholder Request: Main menu with Start, Settings, and Quit buttons — game launches into menu, not gameplay
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-008-01

## Traceability

- **Stakeholder request**: Add a start menu when launching the game with "Start", "Settings", and "Quit" buttons
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-07, REQ-015-08, REQ-015-09, REQ-015-10, REQ-015-27, REQ-015-28, REQ-015-31
- **Branch**: `ticket/EPIC-015-03` from `epic/EPIC-015`

## Description

Create a `MainMenuState` AppState in `com.fps.menu` that serves as the game's entry point. When the game launches, the player sees the main menu (not gameplay). The menu displays:

1. A title/heading (e.g., "FPS Game") above the buttons
2. **"Start"** button — starts a new game (GameManager transitions to PLAYING, gameplay AppStates attach with fresh state)
3. **"Settings"** button — transitions to SettingsMenuState (hides main menu, shows settings)
4. **"Quit"** button — exits the application via `app.stop()`

All buttons use `MenuButton` (TICKET-015-02). Mouse click input is handled by registering a mouse button listener.

Wire MainMenuState into Main.java: register after GameManager. Modify GameManager so the game boots into MAIN_MENU state — gameplay AppStates should NOT be attached at startup (they get attached when "Start" is clicked).

## Acceptance Criteria

- [ ] **AC-01**: `MainMenuState` class exists in `com.fps.menu`, extends `BaseAppState`
- [ ] **AC-02**: MainMenuState creates three `MenuButton` instances: "Start", "Settings", "Quit"
- [ ] **AC-03**: A title BitmapText (e.g., "FPS Game") is displayed above the buttons
- [ ] **AC-04**: Clicking "Start" calls GameManager to transition to PLAYING — gameplay starts with fresh state
- [ ] **AC-05**: Clicking "Settings" triggers transition to settings view (hides main menu, shows SettingsMenuState)
- [ ] **AC-06**: Clicking "Quit" calls `app.stop()` to exit the application
- [ ] **AC-07**: MainMenuState is registered in Main.java after GameManager
- [ ] **AC-08**: The game launches directly into the main menu (MAIN_MENU state) — no splash screen, no immediate gameplay
- [ ] **AC-09**: Buttons use hover effects from MenuButton
- [ ] **AC-10**: Structural tests verify class existence, hierarchy, button creation
- [ ] **AC-11**: `./gradlew check` passes and application launches showing the main menu

## Technical Notes

- MainMenuState registers a mouse button (left click) listener in `initialize()` and checks each button's `isClicked()` in the listener callback
- For hover effects, check `isHovered()` in `update()` each frame using `inputManager.getCursorPosition()`
- Settings button: for now, the SettingsMenuState may not exist yet. Wire it to attach/enable SettingsMenuState and detach/disable MainMenuState. If SettingsMenuState isn't implemented yet, the Settings button can be a no-op placeholder that logs a message.
- GameManager.startGame() should attach all gameplay AppStates (fresh instances) and transition to PLAYING
- Main.java should NOT attach gameplay AppStates at startup anymore — GameManager handles this on "Start" click
- cleanup() must remove all guiNode elements and deregister mouse listener

## Dependencies

- TICKET-015-01 (GameManager, GameState, GameSettings — foundation)
- TICKET-015-02 (MenuButton — reusable button component)

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: New AppState pattern — menu screen, boot sequence change
- **SA guidance**: One AppState per menu screen (KL-010). Game boots into MAIN_MENU — gameplay AppStates NOT attached at startup. GameManager coordinates attachment on Start click.
- **SA consulted during implementation**: No — followed existing SA guidance from EPIC-015 consultation. One AppState per menu screen (KL-010), boot into MAIN_MENU, gameplay states attached by GameManager on Start click. No new architectural decisions needed.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-015-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-03`
- **Commit prefix**: `[TICKET-015-03]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- MenuButton abstraction (TICKET-015-02) made button creation trivial — 3 lines per button
- Structural/reflective test approach (KL-005) caught method signature issues early without needing a display context
- Moving gameplay state attachment from Main.java to GameManager.startGame() cleanly separates boot concerns from gameplay concerns

### What didn't work / surprised me

- Many existing tests across 5 test files (MainTest, GameManagerTest, EnemyStateTest, DebugStateTest, InventoryStateTest) checked Main.java for gameplay state registration order — all needed updating to check GameManager.java instead. The ripple effect was larger than expected for a 3-point ticket.
- KL-026 (forbidden class names in Javadoc) required careful wording in MainMenuState Javadoc to avoid naming ActionListener/RawInputListener directly

### For future reference

- When moving state attachment responsibility between classes (e.g., Main → GameManager), grep all test files for the old class name — registration-order tests are scattered across feature-specific test files, not just the obvious MainTest/GameManagerTest
- Settings button is wired as a no-op placeholder (logs "SettingsMenuState not yet implemented") — TICKET-015-04 will implement SettingsMenuState
- GameManager.GAMEPLAY_STATES lists 9 classes (excludes BulletAppState per ADR-011); BulletAppState is attached separately in startGame()

### Promoted to KNOWLEDGE.md

- _None (learnings are ticket-specific, not broadly applicable yet)_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation)
