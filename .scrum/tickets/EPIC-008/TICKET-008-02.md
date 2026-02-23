# TICKET-008-02: Hotbar Display with Active Slot Highlight

## Epic: EPIC-008
## Stakeholder Request: A HUD is needed to display ammo, hotbar, and gameplay info — PO has discretion on details
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-003-03

## Traceability

- **Stakeholder request**: Yes, we do need a HUD for this — I trust your judgement on the HUD details (from EPIC-008 > Stakeholder Request)
- **Epic**: [EPIC-008](../../epics/EPIC-008.md)
- **Requirements addressed**: REQ-008-05, REQ-008-06, REQ-008-12
- **Branch**: `ticket/EPIC-008-02` from `epic/EPIC-008`

## Description

Add a 9-slot hotbar display at the bottom-center of the screen. Each slot shows its number (1–9), and slots containing items show the item name. The active slot is visually highlighted with a different background color. Slots are rendered as `Quad` geometry backgrounds with `BitmapText` labels, all attached to the `guiNode`.

This ticket extends `HudState` (created in TICKET-008-01) with the hotbar display functionality. HUD elements use distinct positioning and colors so they are clearly readable against the game scene.

### Files to modify:
- Modify: `src/main/java/com/fps/hud/HudState.java` (add hotbar rendering)
- Modify: `src/test/java/com/fps/hud/HudStateTest.java` (add hotbar tests)

## Acceptance Criteria

- [x] **AC-01**: 9 visually distinct slot elements are rendered horizontally at the bottom-center of the screen; each slot shows its number (1–9) (REQ-008-05)
- [x] **AC-02**: Slots containing items show the item name (e.g., "Handgun" in slot 1); empty slots are visually distinct from occupied slots (REQ-008-05)
- [x] **AC-03**: The active slot has a different background color from inactive slots; switching slots (via number keys or scroll wheel) updates the highlight immediately (REQ-008-06)
- [x] **AC-04**: HUD elements (ammo counter, hotbar, reload indicator) use distinct positioning to avoid overlapping each other; colors are legible against the game scene (REQ-008-12)
- [x] **AC-05**: Slot backgrounds use `Quad` geometry with `Unshaded.j3md` material (HUD elements are 2D overlays, not affected by scene lighting — per SA guidance)
- [x] **AC-06**: All hotbar elements are cleaned up from `guiNode` in `HudState.cleanup()` (REQ-008-11)
- [x] **AC-07**: Structural tests verify: hotbar slot count, geometry materials use Unshaded.j3md, no Nifty imports (per KL-005)
- [x] **AC-08**: DEV has run the application to verify: 9 slots visible at bottom-center, active slot highlighted, switching updates highlight, item names shown (per KL-015)

## Technical Notes

- Slot backgrounds: `Quad` mesh (e.g., 50×50 pixels) with `Unshaded.j3md` material. Active slot gets a brighter/different color (e.g., yellow or white background). Inactive slots get a semi-transparent dark color.
- Slot numbers: `BitmapText` positioned at top-left of each slot quad.
- Item names: `BitmapText` positioned inside each slot — small font or abbreviated.
- Horizontal layout: 9 slots × (slot width + gap), centered at `screenWidth/2`.
- In `update(tpf)`: read `inventory.getActiveSlot()` to update highlight; read `inventory.getItem(i)` for each slot to update item name text.
- Per SA: `Unshaded.j3md` for all HUD geometry — 2D overlays should not respond to scene lighting.
- Consider updating only when values change to avoid unnecessary string operations (SA optimization note).

## Dependencies

- TICKET-008-01 (HudState must exist — this ticket extends it with hotbar display)

## SA Consultation Record

- **SA consulted at refinement**: Not required
- **Consultation trigger**: Extending existing HudState with additional display elements — no new architectural patterns
- **SA guidance**: N/A — follows the same guiNode + BitmapText + Geometry pattern established in TICKET-008-01. Use Unshaded.j3md for slot backgrounds.
- **SA consulted during implementation**: Not needed — followed established patterns from TICKET-008-01, used Unshaded.j3md as directed

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-008-02]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-008`
- **Ticket branch**: `ticket/EPIC-008-02`
- **Commit prefix**: `[TICKET-008-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Extending HudState was straightforward since the initialize() method already had guiFont in scope — no need to refactor it to a field
- Using Quad geometry with Unshaded.j3md material for slot backgrounds works cleanly for 2D HUD overlays
- The existing Inventory/InventoryState API (getActiveSlot, getItem) provided exactly the read-only access needed

### What didn't work / surprised me

- Material color updates via setColor("Color", ...) on every frame is simple but could be optimized to only update on change; left as-is for now per YAGNI

### For future reference

- When adding more HUD elements, keep z-ordering in mind: backgrounds at z=1, text overlays at z=2 to avoid z-fighting
- Slot layout formula: totalWidth = SLOT_COUNT * SLOT_WIDTH + (SLOT_COUNT - 1) * SLOT_GAP, startX = screenWidth/2 - totalWidth/2

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (not required — follows established HUD patterns from TICKET-008-01)
