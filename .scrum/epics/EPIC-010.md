# EPIC-010: Debug Visualization Controls

## Status: `accepted`

## Stakeholder Request

> There is a lot of debug info on the screen that I don't need in the normal game. Let's move that to a toggle with F5 for debug info — default would be invisible.

## Epic Summary

Add a `DebugState` AppState that provides an F5 key toggle for jME's built-in stats display (FPS counter, triangle/object/shader/framebuffer/texture counts) and Bullet physics debug wireframes. Both default to off on game launch. The stats display and physics wireframes are hidden until F5 is pressed, and F5 toggles them on/off. This replaces the current behavior where debug info is always visible.

## Business Value

Debug information cluttering the screen during normal gameplay breaks immersion and makes the game feel unfinished. Toggling it off by default gives a clean gameplay experience, while keeping it one keypress away preserves its value as a development tool. This is a quality-of-life improvement for both the stakeholder (clean screen) and the development team (quick debug access).

## Requirements

### Must Have (P1)

- [x] **REQ-010-01**: `DebugState` AppState in package `com.fps.core` manages debug visualization toggles
  - **Test**: `DebugState` extends `BaseAppState`; it is in the `com.fps.core` package

- [x] **REQ-010-02**: F5 key toggles the visibility of jME's built-in stats display (FPS counter and stat panels)
  - **Test**: `MAPPING_TOGGLE_DEBUG` is mapped to `KeyInput.KEY_F5`; pressing F5 toggles `setDisplayStatView()` and `setDisplayFps()` between true and false

- [x] **REQ-010-03**: F5 key also toggles Bullet physics debug wireframes
  - **Test**: Pressing F5 calls `bulletAppState.setDebugEnabled()` to toggle physics wireframe visibility

- [x] **REQ-010-04**: All debug visualizations default to OFF on game launch
  - **Test**: On application start, the stats display is not visible (FPS counter and stat panels hidden); physics debug wireframes are not visible; `PHYSICS_DEBUG` in `Main.java` is changed to `false`

- [x] **REQ-010-05**: `DebugState` owns the `MAPPING_TOGGLE_DEBUG` input mapping and cleans it up in `cleanup()`
  - **Test**: `MAPPING_TOGGLE_DEBUG` is a `public static final String` in `DebugState`; the mapping is registered in `initialize()` and removed in `cleanup()`

- [x] **REQ-010-06**: `DebugState` is registered in `Main.simpleInitApp()` after `HudState` (last custom AppState)
  - **Test**: In `Main.java`, `DebugState` registration appears after `HudState`

- [x] **REQ-010-07**: `Main.java` calls `setDisplayStatView(false)` and `setDisplayFps(false)` in `simpleInitApp()` to hide stats on startup
  - **Test**: `simpleInitApp()` contains calls to `setDisplayStatView(false)` and `setDisplayFps(false)` before or after AppState registration

### Should Have (P2)

_None for this epic._

### Could Have (P3)

_None for this epic._

### Won't Have (this iteration)

- On-screen debug text overlay with custom information (player position, velocity, etc.) — future PI
- Separate toggles for different debug categories (stats vs. physics vs. custom) — F5 toggles everything together for simplicity
- Debug console or command input — future PI

## Scope Boundaries

### In Scope

- `DebugState` AppState in `com.fps.core`
- F5 key input mapping and toggle logic
- `setDisplayStatView()` / `setDisplayFps()` toggling
- `BulletAppState.setDebugEnabled()` toggling
- `PHYSICS_DEBUG = false` change in `Main.java`
- `setDisplayStatView(false)` and `setDisplayFps(false)` calls in `simpleInitApp()`
- Updating `Main.java` to register `DebugState`

### Out of Scope

- Movement mechanics — EPIC-009
- Custom debug information display — future PI
- Any gameplay logic changes

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| PI-001 | blocks this epic | Core application must exist | resolved |
| PI-002 | blocks this epic | BulletAppState must be registered | resolved |
| EPIC-009 | independent | No code dependency | N/A |

### External Dependencies

- None — uses jME built-in `SimpleApplication` methods and `BulletAppState` API

## Open Questions

- None — straightforward feature with clear scope.

## Notes

- SA recommends `DebugState` in `com.fps.core` (not `com.fps.player`) because debug tooling is a cross-cutting concern, not a player domain concern.
- SA recommends F5 because it's a standard debug toggle key in many games and doesn't conflict with any existing mappings.
- `SimpleApplication` auto-registers `StatsAppState` in its constructor — we don't need to manage that AppState, just call the toggle methods on `SimpleApplication`.
- This is a small epic — likely a single ticket during refinement.

## SA Consultation Record

- **SA consulted**: Yes (as part of the broader PI-004 consultation)
- **Consultation trigger**: New AppState (`DebugState`), new capability (debug toggle)
- **SA assessment**: Feasible and trivial. Recommends `DebugState` in `com.fps.core`, F5 toggle, `setDisplayStatView(false)` + `setDisplayFps(false)` in init. No ADR needed — follows established AppState patterns.
- **Resulting changes**: Added REQ-010-07 (explicit `setDisplayStatView(false)` in `simpleInitApp()`) based on SA guidance that the built-in stats must be hidden at startup, not just controlled by `DebugState`.

## PO Acceptance Record

- **Accepted / Rejected**: accepted
- **Date**: 2026-02-23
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
**Consulted**: SA (debug state architecture, input mapping, package placement)
