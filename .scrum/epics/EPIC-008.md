# EPIC-008: Heads-Up Display (HUD)

## Status: `in-progress`

## Stakeholder Request

> I need a real weapons system. For that we first require a basic inventory, let's stick with a hotbar for now. The ammunition of the gun is limited to 10 and can be reloaded with 'R'. The ammo depot is 90 shots + 10 shots initially loaded. Yes, we do need a HUD for this. I trust your judgement on the HUD details.

## Epic Summary

Add a minimal, functional heads-up display that gives the player essential gameplay information. The HUD displays: a 9-slot hotbar at the bottom-center of the screen with the active slot highlighted, an ammo counter showing magazine and reserve counts, a reload indicator that appears during reload, and a crosshair at screen center. The HUD reads state from `InventoryState` and `WeaponState` — it is a pure consumer with no gameplay logic. Built using jME's `guiNode` with `BitmapText` and basic geometry for a prototype-quality overlay.

## Business Value

Without a HUD, the ammo and reload system introduced in EPIC-007 is invisible to the player — they cannot see how many rounds are left, whether they are reloading, or which hotbar slot is active. The HUD transforms opaque internal state into visible, actionable information. A crosshair provides aiming reference. The hotbar display makes the inventory system (EPIC-006) tangible — the player can see their 9 slots and which one is selected. This is the minimum viable UI for an FPS prototype.

## Requirements

### Must Have (P1)

- [ ] **REQ-008-01**: `HudState` AppState in package `com.fps.hud` renders the HUD overlay
  - **Test**: `HudState` extends `BaseAppState`; it attaches HUD elements to the application's `guiNode` on initialization and detaches them on cleanup
- [ ] **REQ-008-02**: Crosshair displayed at the center of the screen
  - **Test**: A crosshair element (text "+" or small geometry) is visible at `(screenWidth/2, screenHeight/2)`; it remains centered if the window is resized
- [ ] **REQ-008-03**: Ammo counter displayed on screen showing current magazine and reserve ammo
  - **Test**: When a weapon is active, text in the format "10 / 90" (magazine / reserve) is visible on screen; the values update in real-time as the player fires and reloads
- [ ] **REQ-008-04**: Ammo counter hidden or shows placeholder when no weapon is active
  - **Test**: When the active hotbar slot is empty (no weapon equipped), the ammo counter either disappears or displays a placeholder (e.g., "-- / --")
- [ ] **REQ-008-05**: Hotbar display showing 9 slots at the bottom-center of the screen
  - **Test**: 9 visually distinct slot elements are rendered horizontally at the bottom-center; each slot shows its number (1-9); slots containing items show the item name; empty slots are visually distinct from occupied slots
- [ ] **REQ-008-06**: Active hotbar slot is visually highlighted
  - **Test**: The currently active slot has a different background color or border from inactive slots; switching slots (via number keys or scroll wheel) updates the highlight immediately
- [ ] **REQ-008-07**: Reload indicator appears during weapon reload
  - **Test**: When `WeaponState`'s active weapon `isReloading()` returns true, a "RELOADING..." text or visual indicator appears on screen; when reload completes, it disappears
- [ ] **REQ-008-08**: `HudState` is registered in `Main.simpleInitApp()` as the last custom AppState (after `WeaponState`)
  - **Test**: In `Main.java`, `HudState` registration appears after all other custom AppState registrations
- [ ] **REQ-008-09**: `HudState` reads state from `InventoryState` and `WeaponState` — it contains no gameplay logic
  - **Test**: `HudState` does not modify `Inventory`, `Weapon`, or any gameplay state; it only calls getter methods (`getActiveSlot()`, `getMagazineAmmo()`, `isReloading()`, etc.) to update display elements
- [ ] **REQ-008-10**: HUD uses jME's `guiNode` with `BitmapText` and/or basic geometry — no external UI framework (no Nifty)
  - **Test**: `HudState` does not import any Nifty classes; all HUD elements are `BitmapText` or `Geometry` attached to the `guiNode`; no XML layout files exist
- [ ] **REQ-008-11**: `HudState` cleans up all HUD elements from `guiNode` in `cleanup()`
  - **Test**: After `HudState.cleanup()` runs, no HUD elements remain on the `guiNode`

### Should Have (P2)

- [ ] **REQ-008-12**: HUD elements use distinct colors/positioning to be clearly readable against the game scene
  - **Test**: Ammo counter, hotbar, and reload indicator are positioned to avoid overlapping each other and use colors (e.g., white text, semi-transparent backgrounds) that are legible against the game's outdoor scene
- [ ] **REQ-008-13**: Ammo counter changes color or flashes when magazine is low (e.g., 3 or fewer rounds)
  - **Test**: When magazine ammo drops to 3 or below, the ammo counter text changes to a warning color (e.g., red or orange)

### Could Have (P3)

- [ ] **REQ-008-14**: Reload progress bar showing reload completion percentage
  - **Test**: During reload, a visual bar or percentage display shows the reload progress from 0% to 100% based on `getReloadProgress()`

### Won't Have (this iteration)

- Settings menu or pause menu — future PI
- Health bar — no health system exists yet
- Kill feed or score display — no enemies or scoring exist yet
- Minimap — future PI
- Hit markers or damage indicators — future PI
- Polished UI design (fonts, icons, themed elements) — prototype quality is sufficient
- Responsive layout system — fixed positioning is acceptable for prototype

## Scope Boundaries

### In Scope

- `HudState` AppState in `com.fps.hud` package
- Crosshair at screen center
- Ammo counter (magazine / reserve)
- 9-slot hotbar display with active slot highlight
- Reload indicator
- All rendering via `guiNode` (`BitmapText`, `Geometry`)
- Updating `Main.java` to register `HudState`

### Out of Scope

- Inventory logic (EPIC-006)
- Weapon logic (EPIC-007)
- Complex UI frameworks (Nifty, Lemur)
- Interactive UI elements (buttons, menus, drag-and-drop)
- Health, score, or other gameplay data not yet in the game

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-006 | blocks this epic | HUD reads `InventoryState.getInventory()` for hotbar slot data | pending |
| EPIC-007 | blocks this epic | HUD reads `WeaponState.getActiveWeapon()` for ammo and reload state | pending |
| PI-001 + PI-002 | blocks this epic | Core application, player states, map must exist | resolved |

### External Dependencies

- None — uses jME built-in `BitmapText`, `BitmapFont`, and `Geometry` which are part of the core engine

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends direct `guiNode` rendering over Nifty GUI — Nifty is semi-deprecated in jME 3.6.1, requires XML layout files (violates KL-012 convention), and is overkill for 4 simple HUD elements.
- SA recommends a single `HudState` over multiple HUD-related AppStates — fragmenting 4 elements across multiple states adds registration order complexity with no benefit.
- HUD is a pure read-only consumer — it queries other states via `getState(XState.class)` but never modifies their data. This maintains clean unidirectional dependencies.
- `BitmapText` uses jME's built-in `guiFont` which is always available — no external font files needed.
- For slot backgrounds, use `Quad` geometry with `Unshaded.j3md` material (HUD elements are 2D overlays and should not respond to scene lighting).

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (HUD/UI), new package (`com.fps.hud`), new capability (on-screen information display)
- **SA assessment**: Feasible and well-scoped. SA recommends: (1) direct `guiNode` with `BitmapText` and `Geometry` — not Nifty; (2) single `HudState`, not split; (3) HUD as pure read-only consumer of `InventoryState` and `WeaponState`; (4) `HudState` registered last in `Main.simpleInitApp()`; (5) `Unshaded.j3md` for HUD geometry (2D overlay should not respond to 3D lighting); (6) update display only when values change to avoid unnecessary string operations.
- **Resulting changes**: Added REQ-008-10 explicitly requiring no Nifty per SA guidance. Added REQ-008-09 explicitly requiring read-only consumer pattern per SA convention. Added REQ-008-13 (low ammo warning color) as P2 based on SA's note about actionable visual feedback.

## PO Acceptance Record

- **Accepted / Rejected**: _pending_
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
**Consulted**: SA (HUD architecture, UI framework choice, rendering approach, state dependencies)
