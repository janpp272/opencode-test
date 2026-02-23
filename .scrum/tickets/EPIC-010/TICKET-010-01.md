# TICKET-010-01: DebugState AppState with F5 Toggle for Stats and Physics Wireframes

## Epic: EPIC-010
## Stakeholder Request: Move debug info to a toggle with F5 — default would be invisible
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-004-02

## Traceability

- **Stakeholder request**: There is a lot of debug info on the screen that I don't need in the normal game. Let's move that to a toggle with F5 for debug info — default would be invisible. (from EPIC-010 > Stakeholder Request)
- **Epic**: [EPIC-010](../../epics/EPIC-010.md)
- **Requirements addressed**: REQ-010-01, REQ-010-02, REQ-010-03, REQ-010-04, REQ-010-05, REQ-010-06, REQ-010-07
- **Branch**: `ticket/EPIC-010-01` from `epic/EPIC-010`

## Description

Create a `DebugState` AppState in `com.fps.core` that provides an F5 key toggle for all debug visualizations. This is a small, self-contained ticket covering the entire EPIC-010 scope:

1. **DebugState AppState**: Create `DebugState` extending `BaseAppState` in `com.fps.core`.
2. **F5 toggle**: Map F5 to `MAPPING_TOGGLE_DEBUG`, toggling jME's stats display (`setDisplayStatView()`, `setDisplayFps()`) and Bullet physics debug wireframes (`BulletAppState.setDebugEnabled()`).
3. **Default OFF**: All debug visualizations default to off on launch. `Main.java` calls `setDisplayStatView(false)` and `setDisplayFps(false)` in `simpleInitApp()`. `PHYSICS_DEBUG` is changed to `false`.
4. **Input ownership**: `DebugState` owns `MAPPING_TOGGLE_DEBUG`, registers in `initialize()`, cleans up in `cleanup()`.
5. **Registration order**: `DebugState` registered in `Main.simpleInitApp()` after `HudState` (last custom AppState).

### Files to create/modify:
- Create: `src/main/java/com/fps/core/DebugState.java`
- Create: `src/test/java/com/fps/core/DebugStateTest.java`
- Modify: `src/main/java/com/fps/core/Main.java` (add DebugState registration, setDisplayStatView(false), setDisplayFps(false), PHYSICS_DEBUG = false)

## Acceptance Criteria

- [ ] **AC-01**: `DebugState` extends `BaseAppState` in `com.fps.core` (REQ-010-01)
- [ ] **AC-02**: `MAPPING_TOGGLE_DEBUG` is mapped to `KeyInput.KEY_F5`; pressing F5 toggles `setDisplayStatView()` and `setDisplayFps()` between true and false (REQ-010-02)
- [ ] **AC-03**: Pressing F5 calls `bulletAppState.setDebugEnabled()` to toggle physics wireframe visibility (REQ-010-03)
- [ ] **AC-04**: On application start, the stats display is not visible; physics debug wireframes are not visible; `PHYSICS_DEBUG` in `Main.java` is `false` (REQ-010-04)
- [ ] **AC-05**: `MAPPING_TOGGLE_DEBUG` is a `public static final String` in `DebugState`; the mapping is registered in `initialize()` and removed in `cleanup()` (REQ-010-05)
- [ ] **AC-06**: In `Main.java`, `DebugState` registration appears after `HudState` (REQ-010-06)
- [ ] **AC-07**: `simpleInitApp()` contains calls to `setDisplayStatView(false)` and `setDisplayFps(false)` (REQ-010-07)
- [ ] **AC-08**: Structural tests verify: DebugState extends BaseAppState, is in com.fps.core, MAPPING_TOGGLE_DEBUG constant exists, Main.java references DebugState (per KL-005)
- [ ] **AC-09**: DEV has run the application to verify: debug info hidden on launch, F5 toggles stats and physics wireframes on/off (per KL-015)

## Technical Notes

- Per SA: `DebugState` in `com.fps.core` (not `com.fps.player`) because debug tooling is a cross-cutting concern.
- `SimpleApplication` auto-registers `StatsAppState` — we don't manage that AppState, just call toggle methods on `SimpleApplication`.
- `DebugState` needs a reference to `BulletAppState` to call `setDebugEnabled()`. Obtain via `getState(BulletAppState.class)` in `initialize()`.
- The toggle should maintain a `boolean debugVisible` field that is flipped on each F5 press.
- Registration order after this ticket: `BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → HudState → DebugState`.
- Per KL-010: Follow the BaseAppState pattern with symmetric initialize/cleanup.

## Dependencies

- None — this is an independent epic with no cross-epic code dependencies.

## SA Consultation Record

- **SA consulted at refinement**: Yes (as part of PI-004 consultation)
- **Consultation trigger**: New AppState (`DebugState`), new capability (debug toggle)
- **SA guidance**: Feasible and trivial. `DebugState` in `com.fps.core`, F5 toggle, `setDisplayStatView(false)` + `setDisplayFps(false)` in init. No ADR needed — follows established AppState patterns.
- **SA consulted during implementation**: Not needed — followed established BaseAppState pattern per SA guidance at refinement. No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-010-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-010`
- **Ticket branch**: `ticket/EPIC-010-01`
- **Commit prefix**: `[TICKET-010-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The BaseAppState pattern (KL-010) made this very straightforward — symmetric initialize/cleanup with input mapping registration/removal follows the exact same pattern as PlayerInputState.
- The `ActionListener` as a field instance (rather than anonymous class) makes cleanup clean — the same reference is passed to both `addListener` and `removeListener`.
- Structural/reflective tests (KL-005) cover all acceptance criteria without needing a display context.

### What didn't work / surprised me

- Nothing unexpected — this was a well-scoped, self-contained ticket with clear acceptance criteria and no cross-dependencies.

### For future reference

- When toggling multiple debug visualizations together, storing a single `boolean debugVisible` flag and applying it to all toggles keeps the state consistent. If future debug features are added (e.g., navmesh overlay, AI debug), they should read from the same flag in DebugState.
- `SimpleApplication` auto-registers `StatsAppState` — we don't need to manage it, just call `setDisplayStatView()`/`setDisplayFps()` on the app itself.

### Promoted to KNOWLEDGE.md

- _None_ (patterns used are already documented in KL-005, KL-010)

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (DebugState architecture, input mapping, package placement — no ADR needed)
