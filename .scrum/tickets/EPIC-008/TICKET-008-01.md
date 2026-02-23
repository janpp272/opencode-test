# TICKET-008-01: HudState AppState with Crosshair and Ammo Counter

## Epic: EPIC-008
## Stakeholder Request: A HUD is needed to display ammo, hotbar, and gameplay info — PO has discretion on details
## Status: `done`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-003-03

## Traceability

- **Stakeholder request**: Yes, we do need a HUD for this — I trust your judgement on the HUD details (from EPIC-008 > Stakeholder Request)
- **Epic**: [EPIC-008](../../epics/EPIC-008.md)
- **Requirements addressed**: REQ-008-01, REQ-008-02, REQ-008-03, REQ-008-04, REQ-008-07, REQ-008-08, REQ-008-09, REQ-008-10, REQ-008-11, REQ-008-13
- **Branch**: `ticket/EPIC-008-01` from `epic/EPIC-008`

## Description

Create `HudState`, a `BaseAppState` in `com.fps.hud` that renders the core HUD overlay using jME's `guiNode`. This ticket implements the crosshair at screen center, the ammo counter (magazine / reserve), the reload indicator, and the low-ammo warning color. HudState is a pure read-only consumer — it queries `InventoryState` and `WeaponState` for display data but never modifies gameplay state.

All HUD elements use `BitmapText` (from jME's built-in `guiFont`) and/or basic `Geometry` attached to the `guiNode`. No Nifty or external UI framework.

This ticket also updates `Main.java` to register `HudState` as the last custom AppState.

### Files to create/modify:
- Create: `src/main/java/com/fps/hud/HudState.java`
- Create: `src/test/java/com/fps/hud/HudStateTest.java`
- Modify: `src/main/java/com/fps/core/Main.java` (add HudState registration as last AppState)

## Acceptance Criteria

- [ ] **AC-01**: `HudState` extends `BaseAppState` in `com.fps.hud`; attaches HUD elements to `guiNode` on initialization; detaches all in `cleanup()` (REQ-008-01, REQ-008-11)
- [ ] **AC-02**: A crosshair element (text "+" or small geometry) is visible at screen center `(screenWidth/2, screenHeight/2)` (REQ-008-02)
- [ ] **AC-03**: When a weapon is active, an ammo counter in format "10 / 90" (magazine / reserve) is visible; values update in real-time as player fires and reloads (REQ-008-03)
- [ ] **AC-04**: When the active hotbar slot is empty (no weapon), the ammo counter displays "-- / --" or is hidden (REQ-008-04)
- [ ] **AC-05**: When `WeaponState`'s active weapon `isReloading()` is true, a "RELOADING..." text appears; when reload completes, it disappears (REQ-008-07)
- [ ] **AC-06**: `HudState` is registered in `Main.simpleInitApp()` as the last custom AppState (after `WeaponState`) (REQ-008-08)
- [ ] **AC-07**: `HudState` only reads from `InventoryState` and `WeaponState` — no gameplay state is modified (REQ-008-09)
- [ ] **AC-08**: No Nifty imports or XML layout files — all elements are `BitmapText` or `Geometry` on `guiNode` (REQ-008-10)
- [ ] **AC-09**: When magazine ammo ≤ 3, the ammo counter text changes to a warning color (e.g., red or orange) (REQ-008-13)
- [ ] **AC-10**: Structural tests verify: HudState extends BaseAppState, is in com.fps.hud, no Nifty imports, Main.java has HudState registered last (per KL-005)
- [ ] **AC-11**: DEV has run the application to verify: crosshair at center, ammo counter updates on fire/reload, reload indicator appears/disappears, low ammo warning color (per KL-015)

## Technical Notes

- `BitmapText` uses `app.getAssetManager().loadFont("Interface/Fonts/Default.fnt")` — jME's built-in font, always available.
- Crosshair: `new BitmapText(guiFont)` with text "+", positioned at `(settings.getWidth()/2 - textWidth/2, settings.getHeight()/2 + textHeight/2)`.
- Ammo counter: Position in lower-right area of screen. Update text in `update(tpf)` by reading `weaponState.getActiveWeapon().getMagazineAmmo()` and `getReserveAmmo()`.
- Reload indicator: A `BitmapText` set to "RELOADING..." positioned above or near the ammo counter. Toggle visibility based on `isReloading()`.
- Low ammo warning: Change `BitmapText.setColor()` to `ColorRGBA.Red` or `ColorRGBA.Orange` when magazine ≤ 3.
- HudState reads state via `getState(InventoryState.class)` and `getState(WeaponState.class)`.
- Per SA: use `Unshaded.j3md` for any HUD geometry (2D overlays should NOT respond to 3D scene lighting — KL-020 note).
- Registration order after this ticket: `BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → HudState`.

## Dependencies

- TICKET-006-02 (InventoryState — HudState reads active slot from it)
- TICKET-007-02 (WeaponState — HudState reads weapon ammo/reload state from it)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New package (`com.fps.hud`), new AppState, cross-state reading pattern
- **SA guidance**: Direct guiNode rendering with BitmapText and Geometry — no Nifty. Single HudState (not split). Pure read-only consumer of InventoryState and WeaponState. Unshaded.j3md for HUD geometry. Registered last in Main. See epic SA consultation record.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-008-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-008`
- **Ticket branch**: `ticket/EPIC-008-01`
- **Commit prefix**: `[TICKET-008-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- BitmapText with jME's built-in `guiFont` was sufficient for all HUD text elements (crosshair "+", ammo counter "10 / 90", reload indicator "RELOADING...") — no need for external UI frameworks
- Pure read-only consumer pattern kept HudState cleanly decoupled from gameplay logic; it only queries InventoryState and WeaponState, never mutates them
- `CullHint.Always` / `CullHint.Inherit` toggle pattern for reload indicator visibility was simple and effective — avoids repeated attach/detach from guiNode
- SA guidance to use `Unshaded.j3md` for HUD geometry was correct — 2D overlays must not respond to 3D scene lighting
- All 16 structural tests passed on first full run, and CO review was approved with zero requested changes

### What didn't work / surprised me

- `WeaponState` did not initially expose a public `getActiveWeapon()` getter — HudState needed this to read magazine ammo, reserve ammo, and reload status. Had to add the getter to WeaponState as part of this ticket's implementation. Cross-state API dependencies should be identified earlier during refinement
- Low-ammo warning threshold (magazine ≤ 3) and color choice (orange via `ColorRGBA.Orange`) were not fully specified in requirements — had to make a judgement call. Worked out fine but could have been clarified upfront

### For future reference

- When creating a new AppState that reads from existing AppStates, verify the required public API (getters) exists on those states before starting implementation — add missing getters as part of the ticket scope
- `CullHint.Always`/`Inherit` is the preferred pattern for toggling HUD element visibility rather than attaching/detaching nodes each frame
- HUD text positioning uses screen-space coordinates from `AppSettings` (`getWidth()`/`getHeight()`) — remember that BitmapText y-coordinates are baseline-relative, so centering requires `screenHeight/2 + textHeight/2`
- Registration order matters: HudState must be registered last (after WeaponState and InventoryState) in `Main.simpleInitApp()` to ensure the states it reads from are available

### Promoted to KNOWLEDGE.md

- CullHint.Always/Inherit toggle pattern for HUD element visibility (avoids attach/detach churn)
- Cross-state API dependencies: verify public getters exist on consumed AppStates before starting consumer implementation

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (HUD architecture, guiNode rendering, read-only consumer pattern)
