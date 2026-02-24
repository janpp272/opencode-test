# TICKET-015-06: SettingsMenuState — Mouse Sensitivity & Master Volume

## Epic: EPIC-015
## Stakeholder Request: Settings menu with mouse sensitivity and master volume controls
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-008-02

## Traceability

- **Stakeholder request**: Settings menu should have mouse sensitivity and master volume controls
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-16, REQ-015-17, REQ-015-18, REQ-015-32
- **Branch**: `ticket/EPIC-015-06` from `epic/EPIC-015`

## Description

Create a `SettingsMenuState` AppState in `com.fps.menu` that provides controls for mouse sensitivity and master volume, accessible from the main menu.

Key components:
1. **SettingsMenuState** extends `BaseAppState` in `com.fps.menu`
2. **Mouse sensitivity control** — adjustable value (e.g., +/- buttons or slider-style UI), reads/writes to `GameSettings.sensitivity`
3. **Master volume control** — adjustable value, reads/writes to `GameSettings.volume`, applies immediately via `app.getListener().setVolume()`
4. **"Back" button** — returns to MainMenuState (hides settings, shows main menu)

Additionally, wire PlayerControlState to read sensitivity from GameSettings instead of the hardcoded `PlayerInputState.MOUSE_SENSITIVITY` constant. PlayerControlState should look up GameManager via `getState()` and read `gameManager.getGameSettings().getSensitivity()` each frame in `onAnalog()`.

## Acceptance Criteria

- [x] **AC-01**: `SettingsMenuState` class exists in `com.fps.menu`, extends `BaseAppState`
- [x] **AC-02**: Settings menu displays mouse sensitivity control with current value
- [x] **AC-03**: Settings menu displays master volume control with current value
- [x] **AC-04**: Settings menu has a "Back" button that returns to the main menu
- [x] **AC-05**: Changing sensitivity updates `GameSettings.sensitivity` — PlayerControlState reads this value for camera rotation
- [x] **AC-06**: Changing volume calls `app.getListener().setVolume()` with the new value — takes effect immediately
- [x] **AC-07**: PlayerControlState no longer reads from hardcoded `PlayerInputState.MOUSE_SENSITIVITY` — reads from GameSettings instead
- [x] **AC-08**: Controls use +/- buttons or slider-style UI (REQ-015-32, P3 could-have, attempt if feasible)
- [x] **AC-09**: SettingsMenuState is registered in Main.java after GameManager
- [x] **AC-10**: Structural tests verify class existence, settings read/write, sensitivity source change
- [x] **AC-11**: `./gradlew check` passes and settings changes work correctly

## Technical Notes

- Use MenuButton for "Back", and for +/- increment/decrement buttons flanking a value display
- Sensitivity range: 0.1 to 3.0 (step 0.1), default 1.0
- Volume range: 0.0 to 1.0 (step 0.1), default 1.0
- `app.getListener().setVolume(float)` is the jME API for global audio volume
- PlayerControlState currently reads `PlayerInputState.MOUSE_SENSITIVITY` on line 400 — change to read from GameSettings
- SettingsMenuState and MainMenuState coordinate: when "Settings" is clicked, MainMenuState hides, SettingsMenuState shows. When "Back" is clicked, reverse.
- Settings are in-memory only (GameSettings POJO) — no disk persistence

## Dependencies

- TICKET-015-01 (GameManager + GameSettings — settings storage)
- TICKET-015-02 (MenuButton — reusable buttons)
- TICKET-015-05 (Game Reset — GameManager.startGame() must be working for clean state after settings changes)

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: Cross-module change — PlayerControlState reads sensitivity from GameSettings
- **SA guidance**: GameManager holds GameSettings reference. PlayerControlState reads from it each frame. In-memory POJO designed for future serialization but no disk I/O this epic.
- **SA consulted during implementation**: No additional consultation needed — followed SA guidance from refinement (GameManager holds GameSettings, PlayerControlState reads from it each frame). No new libraries, patterns, or structural changes introduced beyond what was prescribed.

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-015-06]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-06`
- **Commit prefix**: `[TICKET-015-06]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- PauseMenuState provided an excellent reference pattern for SettingsMenuState — same lifecycle pattern (onEnable/onDisable for UI attach/detach), same MenuButton usage, same hover-in-update pattern. Following established patterns made implementation fast and consistent.
- The GameSettings POJO from TICKET-015-01 was cleanly designed for this use case — simple get/set, no boilerplate.
- Using `Math.round(value * 10f) / 10f` to prevent floating-point drift on repeated +/- operations was a necessary detail — without it, values like 0.7000001 would appear in the UI.

### What didn't work / surprised me

- PlayerControlState.onAnalog() needed a null-safe fallback for GameManager — during the brief window between AppState attachment and initialization, getState() can return null. The fallback to the hardcoded constant prevents a NullPointerException in edge cases.

### For future reference

- Menu state coordination pattern: MainMenuState.setEnabled(false) + SettingsMenuState.setEnabled(true) is a clean way to switch between menus without detaching/reattaching states. Both states use onEnable/onDisable to manage guiNode attachment, so the UI swap is clean.
- For future settings controls (e.g., keybinds, graphics quality), this same +/- button row pattern can be reused by adding more rows to SettingsMenuState.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation)
