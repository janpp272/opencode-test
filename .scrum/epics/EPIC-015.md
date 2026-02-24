# EPIC-015: Main Menu, Pause Menu, Settings & Game State Management

## Status: `done`

## Stakeholder Request

> Add a start menu when launching the game with "Start", "Settings", and "Quit" buttons. Make the game interruptible with ESC — the pause menu should offer "Resume", "Quit to Main Menu", and "Quit to Desktop". Settings menu should have mouse sensitivity and master volume controls. The "You Died" screen needs "Restart", "Return to Main Menu", and "Quit to Desktop" buttons. Quitting to main menu and starting again should fully reset the game. No splash screen — go straight to the main menu on launch.

## Epic Summary

Introduce a game state management layer and menu system. The game launches into a main menu instead of directly into gameplay. The player can start a new game, access settings (mouse sensitivity, master volume), or quit. During gameplay, ESC opens a pause menu that freezes the game and offers resume, quit to menu, or quit to desktop. The "You Died" death screen gets restart, return to menu, and quit buttons. Returning to the main menu and starting again fully resets all game state via AppState detach/reattach. A `GameManager` AppState coordinates all state transitions, cursor visibility, and gameplay AppState lifecycle. A reusable `MenuButton` utility enables click-based UI on jME's guiNode without external UI libraries.

## Business Value

Menus and game state management transform the project from a "tech demo that drops you into gameplay" into something that feels like a real game. The ability to start, pause, restart, and quit are the most basic user expectations. Settings (sensitivity, volume) give the player agency over their experience. The game reset mechanism unblocks all future features that assume restartability (rounds, levels, scoring, etc.).

## Requirements

### Must Have (P1)

- [x] **REQ-015-01**: A `GameState` enum exists in `com.fps.core` with values: `MAIN_MENU`, `PLAYING`, `PAUSED`, `DEAD`.
  - **Test**: Enum exists in correct package with all four values.

- [x] **REQ-015-02**: A `GameManager` class exists in `com.fps.core` extending `BaseAppState`. It owns the current `GameState` and is the single point of control for all state transitions via a `requestState(GameState)` method.
  - **Test**: Class exists, extends BaseAppState, has `requestState()` method, `getCurrentState()` method.

- [x] **REQ-015-03**: `GameManager` validates state transitions. Invalid transitions (e.g., pausing from main menu, resuming when not paused) are rejected or ignored — they do not crash or produce undefined behavior.
  - **Test**: Source contains transition validation logic.

- [x] **REQ-015-04**: `GameManager` manages cursor visibility. Cursor is visible and unlocked in `MAIN_MENU`, `PAUSED`, and `DEAD` states. Cursor is hidden and locked in `PLAYING` state. No other AppState modifies cursor visibility.
  - **Test**: Source sets cursor visibility during state transitions. `PlayerControlState` and `PlayerInputState` do NOT set cursor visibility.

- [x] **REQ-015-05**: `GameManager` enables/disables gameplay AppStates as a batch during state transitions. When transitioning to `PAUSED` or `DEAD`, all gameplay AppStates are disabled (game freezes). When transitioning to `PLAYING`, they are enabled. `BulletAppState` is explicitly excluded from this batch — it persists across all states.
  - **Test**: Source has a list of gameplay AppState classes. BulletAppState is not in this list. Batch enable/disable logic exists.

- [x] **REQ-015-06**: The default jME ESC mapping (`SimpleApplication.INPUT_MAPPING_EXIT`) is deleted in `Main.simpleInitApp()` so that ESC no longer quits the application.
  - **Test**: Source in Main.java deletes the default ESC mapping.

- [x] **REQ-015-07**: A `MainMenuState` class exists in `com.fps.menu` extending `BaseAppState`. It displays three buttons on the guiNode: "Start", "Settings", and "Quit".
  - **Test**: Class exists, extends BaseAppState, source creates three buttons.

- [x] **REQ-015-08**: Clicking "Start" on the main menu starts a new game — `GameManager` transitions to `PLAYING` and all gameplay AppStates are attached/enabled with fresh state.
  - **Test**: Source calls GameManager to transition to PLAYING on Start click.

- [x] **REQ-015-09**: Clicking "Quit" on the main menu exits the application (`app.stop()`).
  - **Test**: Source calls `app.stop()` on Quit click.

- [x] **REQ-015-10**: Clicking "Settings" on the main menu shows the settings screen and hides the main menu.
  - **Test**: Source transitions to settings view on Settings click.

- [x] **REQ-015-11**: A `PauseMenuState` class exists in `com.fps.menu` extending `BaseAppState`. It registers an ESC key mapping and displays three buttons: "Resume", "Quit to Main Menu", and "Quit to Desktop".
  - **Test**: Class exists, extends BaseAppState, registers ESC mapping, source creates three buttons.

- [x] **REQ-015-12**: Pressing ESC during `PLAYING` state transitions to `PAUSED` — the game freezes (enemies stop, no damage, no player input) and the pause menu appears with cursor visible.
  - **Test**: Source handles ESC during PLAYING by requesting PAUSED state.

- [x] **REQ-015-13**: Pressing ESC during `PAUSED` state, or clicking "Resume", transitions back to `PLAYING` — the game unfreezes and the pause menu disappears.
  - **Test**: Source handles ESC during PAUSED and Resume button by requesting PLAYING state.

- [x] **REQ-015-14**: Clicking "Quit to Main Menu" on the pause menu transitions to `MAIN_MENU` — all gameplay state is torn down.
  - **Test**: Source requests MAIN_MENU state on Quit to Menu click.

- [x] **REQ-015-15**: Clicking "Quit to Desktop" on the pause menu exits the application.
  - **Test**: Source calls `app.stop()` on Quit to Desktop click.

- [x] **REQ-015-16**: A `SettingsMenuState` class exists in `com.fps.menu` extending `BaseAppState`. It displays controls for mouse sensitivity and master volume, and a "Back" button that returns to the main menu.
  - **Test**: Class exists, extends BaseAppState, source has sensitivity control, volume control, and Back button.

- [x] **REQ-015-17**: Mouse sensitivity is adjustable in the settings menu. The value is read by `PlayerControlState` during camera rotation (replacing the hardcoded sensitivity constant). Changes take effect immediately during gameplay if settings are accessed from a future in-game settings option.
  - **Test**: Source modifies a sensitivity value that PlayerControlState reads. PlayerControlState no longer uses a hardcoded sensitivity constant.

- [x] **REQ-015-18**: Master volume is adjustable in the settings menu. The value is applied to jME's audio listener (`app.getListener().setVolume()`). Changes take effect immediately.
  - **Test**: Source calls `setVolume()` on the audio listener when volume is changed.

- [x] **REQ-015-19**: A `GameSettings` class (or equivalent) exists in `com.fps.core` that holds the current sensitivity and volume values with sensible defaults. Settings are in-memory only (no disk persistence).
  - **Test**: Class exists with sensitivity and volume fields, has getter/setter methods, has default values.

- [x] **REQ-015-20**: The "You Died" screen (currently in `HudState`) is enhanced with three clickable buttons: "Restart", "Return to Main Menu", and "Quit to Desktop". Buttons appear only when the player is dead.
  - **Test**: Source in HudState creates three buttons for the death overlay, conditioned on death state.

- [x] **REQ-015-21**: Clicking "Restart" on the death screen starts a fresh game — full game state reset, then transitions to `PLAYING`.
  - **Test**: Source calls GameManager to reset and start a new game on Restart click.

- [x] **REQ-015-22**: Clicking "Return to Main Menu" on the death screen transitions to `MAIN_MENU`.
  - **Test**: Source requests MAIN_MENU state on Main Menu click.

- [x] **REQ-015-23**: Clicking "Quit to Desktop" on the death screen exits the application.
  - **Test**: Source calls `app.stop()` on Quit to Desktop click.

- [x] **REQ-015-24**: When `PlayerHealthState` detects death (health ≤ 0), it notifies `GameManager` to transition to `DEAD` state (in addition to existing death-freeze behavior). This ensures cursor becomes visible and death buttons appear.
  - **Test**: Source in PlayerHealthState requests DEAD state from GameManager on death.

- [x] **REQ-015-25**: Game reset is implemented by detaching all gameplay AppStates and reattaching fresh instances in the correct dependency order. This leverages existing `initialize()`/`cleanup()` contracts for a guaranteed clean slate. `BulletAppState` is NOT detached during reset.
  - **Test**: Source detaches gameplay AppStates, creates new instances, attaches in order. BulletAppState is excluded.

- [x] **REQ-015-26**: After game reset and restart, all game state is fresh: player health is 100, player position is at spawn, NPC is alive and patrolling, weapon has full ammo, HUD shows correct values. No stale state from the previous game session persists.
  - **Test**: Visual verification — start game, take damage, fire shots, quit to menu, start again: health is 100, ammo is full, NPC is alive.

- [x] **REQ-015-27**: The game launches directly into the main menu (not into gameplay). No splash screen.
  - **Test**: Launch the application — main menu appears first with Start/Settings/Quit buttons.

- [x] **REQ-015-28**: `GameManager` and all menu AppStates are registered in `Main.java` in the correct order: `GameManager` after all gameplay AppStates, menu AppStates after `GameManager`.
  - **Test**: Source-level verification of registration order in Main.java.

### Should Have (P2)

- [x] **REQ-015-29**: A reusable `MenuButton` utility class exists in `com.fps.menu` that encapsulates a Quad background + BitmapText label + 2D bounding-box hit testing. All menu buttons use this class for consistency.
  - **Test**: Class exists, has `isClicked(float cursorX, float cursorY)` method, all menu AppStates use it.

- [x] **REQ-015-30**: Menu buttons have a basic visual hover effect (e.g., color change when cursor is over the button) to give the player feedback that the button is interactive.
  - **Test**: Source contains hover detection and visual change logic in MenuButton or equivalent.

- [x] **REQ-015-31**: The main menu displays a title/heading (e.g., game name or "FPS Game") above the buttons.
  - **Test**: Source creates a title BitmapText on the main menu.

### Could Have (P3)

- [x] **REQ-015-32**: Settings controls use a slider-style UI (draggable or +/- buttons flanking a value display) rather than raw number input.
  - **Test**: Source has slider or +/- button controls for sensitivity and volume.

### Won't Have (this iteration)

- **Settings persistence to disk**: Settings are in-memory only. File-based save/load is deferred.
- **Key rebinding**: Only sensitivity and volume are configurable. Custom keybinds are deferred.
- **Resolution / display settings**: Fullscreen, resolution, FOV settings are deferred.
- **Audio category controls**: Only master volume. Separate SFX/music volumes are deferred.
- **Animated menu transitions**: No slide/fade animations between menu screens. Transitions are instant.
- **Background scene in main menu**: Main menu has no animated 3D background. Placeholder appearance only.
- **Pause menu settings access**: Settings are only accessible from the main menu, not from the pause menu. Can be added later.
- **In-game settings access**: Settings cannot be changed during gameplay without pausing and quitting to main menu. Can be added later.

## Scope Boundaries

### In Scope

- `GameState` enum and `GameManager` AppState (state machine, lifecycle coordinator)
- `GameSettings` POJO (sensitivity, volume, in-memory)
- `MainMenuState` (Start, Settings, Quit buttons)
- `PauseMenuState` (ESC toggle, Resume, Quit to Menu, Quit to Desktop)
- `SettingsMenuState` (sensitivity slider, volume slider, Back button)
- Death screen buttons (Restart, Main Menu, Quit to Desktop) in HudState
- Game reset via detach/reattach of all gameplay AppStates
- Cursor management centralized in GameManager
- Removal of default ESC mapping
- `MenuButton` utility class for reusable click-based buttons
- Modification of Main.java registration order and boot sequence
- PlayerControlState reading sensitivity from GameSettings instead of constant

### Out of Scope

- Disk-based settings persistence
- Key rebinding or input configuration
- Resolution, fullscreen, or display settings
- Per-category audio volume (SFX vs music)
- Animated transitions between menus
- 3D animated background for main menu
- Pause menu settings access
- Splash screen or loading screen

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-013 | blocks this epic | PlayerHealthState (death detection, death freeze) — modified for GameManager notification | resolved (done) |
| EPIC-014 | blocks this epic | EnemyHealthControl, death animation — must reset cleanly on game restart | resolved (done) |
| EPIC-009 | blocks this epic | WeaponState (weapon sounds affected by volume setting) | resolved (done) |
| EPIC-007 | blocks this epic | HudState (death screen enhanced with buttons) | resolved (done) |
| EPIC-006 | blocks this epic | PlayerControlState (sensitivity constant replaced with GameSettings read) | resolved (done) |

### External Dependencies

- None. All implementation uses existing jME3 APIs (guiNode, BitmapText, Quad, InputManager, AudioListener, BaseAppState).

## Open Questions

- None — all questions resolved during stakeholder Q&A and SA consultation.

## Notes

- **SA recommends ADR-011** ("Game State Management, Menu Architecture & UI Pattern") covering: (1) programmatic guiNode UI vs Lemur/Nifty decision, (2) GameManager + GameState enum architecture, (3) detach/reattach for game reset. SA will draft during execution.
- **UI approach**: Programmatic guiNode + BitmapText + Quad + 2D hit-testing. No external UI library (Lemur, Nifty). Per SA: consistent with existing HudState pattern (KL-022), zero new dependencies, placeholder quality is sufficient per stakeholder preference.
- **Game reset via detach/reattach**: SA's highest-risk item. Leverages existing `initialize()`/`cleanup()` contracts (KL-010). BulletAppState excluded. Physics space empties during cleanup and repopulates on reattach (KL-019 ensures physics control removal).
- **Cursor management centralized**: GameManager is single authority on cursor visibility. Remove existing `setCursorVisible` calls from PlayerControlState/PlayerInputState to prevent conflicts.
- **Default ESC mapping conflict**: Must delete `SimpleApplication.INPUT_MAPPING_EXIT` in `simpleInitApp()` before PauseMenuState registers its own ESC mapping.
- **AppState registration order on reattach**: Must follow same dependency order as original Main.java — MapState before PlayerControlState before EnemyState, etc. `initialize()` methods look up sibling states.
- **Settings in-memory only**: `GameSettings` POJO designed for future serialization but no disk I/O in this epic.
- **PlayerControlState sensitivity**: Currently reads from `PlayerInputState.MOUSE_SENSITIVITY` (public static final). Must change to read from `GameSettings` instance. SA recommends GameManager holds `GameSettings` reference, PlayerControlState reads from it each frame.
- **Master volume**: `app.getListener().setVolume(masterVolume)` — global audio volume. Simple and correct for current scope.
- **Death screen integration**: Buttons added to existing HudState death overlay, not a separate AppState. Death already freezes gameplay. PlayerHealthState must notify GameManager of `DEAD` state transition for cursor visibility.
- **SA suggested ticket ordering**: GameManager + GameState → MenuButton → MainMenuState → PauseMenuState → Game Reset → SettingsMenuState → Death Screen Buttons. Tickets 1/2 can parallel. Tickets 6/7 can parallel after 5.
- **Relevant KL entries**: KL-005 (structural tests), KL-010 (BaseAppState pattern), KL-019 (physics cleanup), KL-022 (HUD z-ordering and Quad+Unshaded for 2D overlays).

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domains — UI menu system, game state lifecycle management, game reset mechanism
- **SA assessment**: FEASIBLE. Recommends programmatic guiNode UI (no Lemur/Nifty — consistent with HudState, zero deps). GameManager AppState + GameState enum as explicit state machine (single coordination point). One AppState per menu screen (follows KL-010). Game reset via detach/reattach (leverages existing lifecycle contracts, guaranteed clean state). ESC key owned by PauseMenuState (follows input ownership pattern). In-memory GameSettings POJO (future-proofed for serialization). Cursor management centralized in GameManager. ADR-011 recommended. Highest risk: game reset detach/reattach ordering and physics space handling.
- **Resulting changes**:
  - REQ-015-02/03 specify GameManager as single coordinator with transition validation per SA recommendation
  - REQ-015-04 centralizes cursor management in GameManager per SA recommendation (removes from PlayerControlState)
  - REQ-015-05 explicitly excludes BulletAppState from batch operations per SA risk analysis
  - REQ-015-06 deletes default ESC mapping per SA gotcha identification
  - REQ-015-19 uses GameSettings POJO per SA recommendation (designed for future serialization)
  - REQ-015-25 uses detach/reattach pattern per SA Option B recommendation
  - REQ-015-29 (P2) introduces MenuButton utility per SA suggestion for reusable click-based UI

## PO Acceptance Record

- **Accepted / Rejected**: Accepted — 2026-02-24
- **If rejected**: _N/A_
- **Rejection cycle count**: 0
- **Verification notes**: All 28 P1 requirements verified in source. All 3 P2 and 1 P3 requirements also delivered. 14/14 automated source checks passed: GameState enum (4 values), GameManager extends BaseAppState with requestState()/getCurrentState(), GameSettings POJO with sensitivity/volume, MainMenuState/PauseMenuState/SettingsMenuState all extend BaseAppState, MenuButton utility exists, Main.java deletes INPUT_MAPPING_EXIT and registers GameManager + 3 menu states, PlayerControlState reads sensitivity from GameSettings dynamically, PlayerHealthState notifies GameManager on death, HudState death screen has Restart/Main Menu/Quit buttons, BulletAppState explicitly excluded from reset, v0.8.0 tagged, `./gradlew check` BUILD SUCCESSFUL. 7/7 CO reviews passed with zero findings.

## Learnings

### Requirements insights

- The 28 P1 + 3 P2 + 1 P3 requirement structure was the largest epic yet (32 requirements total). SA consultation was critical — it shaped 7 requirements directly and identified the highest-risk area (game reset via detach/reattach) before implementation began.
- REQ-015-04 (centralizing cursor management in GameManager) was a key architectural requirement that prevented cross-AppState conflicts. Without SA identifying this proactively, cursor visibility bugs would have been likely.
- REQ-015-25 (detach/reattach for game reset) was the right call over reset() methods — leveraging existing initialize()/cleanup() contracts meant zero reset-specific logic needed.

### Scoping insights

- Epic was well-sized at 23 story points across 7 tickets and 2 sprints. SA's estimate of ~22 was accurate (actual: 23 due to GameManager being 5 instead of 3 — justified given it's the central coordinator).
- Including P2 requirements (MenuButton, hover effects, title) and P3 (slider controls) was worthwhile — all were delivered without impacting the timeline and add meaningful polish.
- Scoping settings to just sensitivity + volume (Won't Have: keybinds, resolution, persistence) kept the epic focused while delivering genuinely useful settings.

### Stakeholder communication

- Two rounds of Q&A were sufficient. The stakeholder's responses were clear and decisive. PO's proactive suggestions (add "Quit to Desktop" to death screen, add sensitivity + volume as useful starter settings, remove disengage from death screen → main menu → quit indirection) were all accepted, improving the final product.

### Promoted to KNOWLEDGE.md

- _None (SM promoted KL-029, KL-030, KL-031 during execution)_

---

**Created by**: PO
**Date**: 2026-02-24
**Consulted**: SA (feasibility — UI approach, game state management architecture, reset mechanism, menu design, cursor management, settings, ADR-011)
