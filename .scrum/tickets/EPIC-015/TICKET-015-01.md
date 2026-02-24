# TICKET-015-01: GameManager AppState, GameState Enum & GameSettings POJO

## Epic: EPIC-015
## Stakeholder Request: Add game state management — main menu, pause, death states with proper transitions and cursor management
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-008-01

## Traceability

- **Stakeholder request**: Add a start menu, pause menu, settings, death screen buttons, and full game reset
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-01, REQ-015-02, REQ-015-03, REQ-015-04, REQ-015-05, REQ-015-06, REQ-015-19, REQ-015-28
- **Branch**: `ticket/EPIC-015-01` from `epic/EPIC-015`

## Description

Create the foundational game state management infrastructure. This ticket introduces three new classes:

1. **`GameState` enum** in `com.fps.core` — defines the four game states: `MAIN_MENU`, `PLAYING`, `PAUSED`, `DEAD`.

2. **`GameManager` class** in `com.fps.core` extending `BaseAppState` — the single coordinator for all state transitions. It owns:
   - Current `GameState` tracking via `requestState(GameState)` and `getCurrentState()`
   - State transition validation (invalid transitions silently rejected, never crash)
   - Cursor visibility management (visible in MAIN_MENU/PAUSED/DEAD, hidden in PLAYING)
   - Gameplay AppState batch enable/disable (freeze/unfreeze game on pause/death)
   - BulletAppState is explicitly EXCLUDED from batch operations

3. **`GameSettings` class** in `com.fps.core` — in-memory POJO holding sensitivity (float) and volume (float) with sensible defaults. No disk persistence.

4. **Modify `Main.java`**:
   - Delete the default jME ESC mapping (`SimpleApplication.INPUT_MAPPING_EXIT`) in `simpleInitApp()`
   - Register `GameManager` after all gameplay AppStates, before menu AppStates
   - Remove existing cursor visibility calls from `PlayerControlState.initialize()` and `PlayerControlState.cleanup()` (cursor management moves to GameManager)

This ticket is the foundation — all other EPIC-015 tickets depend on it.

## Acceptance Criteria

- [ ] **AC-01**: `GameState` enum exists in `com.fps.core` with values `MAIN_MENU`, `PLAYING`, `PAUSED`, `DEAD`
- [ ] **AC-02**: `GameManager` class exists in `com.fps.core`, extends `BaseAppState`, has `requestState(GameState)` and `getCurrentState()` methods
- [ ] **AC-03**: `GameManager` validates state transitions — invalid transitions (e.g., MAIN_MENU→PAUSED, PLAYING→MAIN_MENU without going through reset) are rejected without crash
- [ ] **AC-04**: `GameManager` sets cursor visible in MAIN_MENU/PAUSED/DEAD states, cursor hidden in PLAYING state
- [ ] **AC-05**: `GameManager` has a list of gameplay AppState classes and batch-enables them on PLAYING, batch-disables on PAUSED/DEAD. `BulletAppState` is NOT in this list.
- [ ] **AC-06**: `GameSettings` class exists in `com.fps.core` with sensitivity (float, default 1.0) and volume (float, default 1.0) fields, getters, and setters
- [ ] **AC-07**: `Main.simpleInitApp()` deletes `SimpleApplication.INPUT_MAPPING_EXIT` before any input registration
- [ ] **AC-08**: `PlayerControlState` no longer calls `inputManager.setCursorVisible()` in initialize() or cleanup()
- [ ] **AC-09**: `GameManager` is registered in `Main.java` after all gameplay AppStates
- [ ] **AC-10**: Structural tests verify class existence, hierarchy, method signatures, enum values, and GameSettings defaults
- [ ] **AC-11**: `./gradlew check` passes and application launches without errors

## Technical Notes

- GameManager should hold a reference to GameSettings and expose it via `getGameSettings()`
- Valid state transitions to consider: MAIN_MENU→PLAYING, PLAYING→PAUSED, PAUSED→PLAYING, PAUSED→MAIN_MENU, PLAYING→DEAD, DEAD→MAIN_MENU, DEAD→PLAYING (restart)
- The gameplay AppState list should include: MapState, PlayerInputState, PlayerControlState, InventoryState, WeaponState, EnemyState, PlayerHealthState, HudState, DebugState
- For now, GameManager.initialize() should set initial state to MAIN_MENU (but gameplay still starts immediately since menus don't exist yet — later tickets wire this up)
- KL-010: Follow BaseAppState lifecycle pattern
- KL-005: Structural/reflective tests only

## Dependencies

- None — this is the foundation ticket

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: New architectural pattern — game state machine, centralized cursor management
- **SA guidance**: GameManager as single coordinator (REQ-015-02/03). Programmatic state machine with validated transitions. Cursor management centralized — remove from PlayerControlState. BulletAppState excluded from batch ops. ADR-011 recommended.
- **SA consulted during implementation**: Not needed — implementation followed ADR-011 directly, no new patterns or libraries introduced

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-015-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-01`
- **Commit prefix**: `[TICKET-015-01]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- GameSettings as a plain POJO with no jME dependencies enabled full behavioral testing (not just structural) — all getters/setters tested with actual values
- The VALID_TRANSITIONS map using EnumSet is clean and readable — transition validation is a simple map lookup
- GameManager.initialize() setting state directly to PLAYING (bypassing requestState) avoids the MAIN_MENU→PLAYING transition which would batch-enable states that are already enabled

### What didn't work / surprised me

- Had to be careful with the setCursorVisible absence test in PlayerControlState (KL-026) — Javadoc/comments can contain the forbidden method name. Used line-by-line scanning that skips comment lines to avoid false positives.
- GameManager.initialize() cannot use requestState() for the initial PLAYING state because the transition MAIN_MENU→PLAYING would call applyGameplayStates() which tries to enable states that may not be fully initialized yet. Direct state assignment is safer for the bootstrap case.

### For future reference

- When later tickets implement MAIN_MENU boot sequence, GameManager.initialize() should stay at MAIN_MENU and NOT call requestState(PLAYING). The menu states will trigger the transition.
- BulletAppState exclusion from GAMEPLAY_STATES is critical — adding it would cause physics to be disabled during pause, which may not properly resume. This must be maintained as new AppStates are added.
- The GAMEPLAY_STATES list order should match Main.java registration order for consistency and future detach/reattach reset (ADR-011 Decision 4).

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation), DEV (effort sanity-check)
