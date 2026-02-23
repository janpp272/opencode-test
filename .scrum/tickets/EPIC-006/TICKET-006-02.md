# TICKET-006-02: InventoryState AppState (Hotbar Input, Slot Switching, Main.java Registration)

## Epic: EPIC-006
## Stakeholder Request: A real weapons system requires a basic inventory/hotbar — modular, 9 slots, player spawns with a handgun in slot 1
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-003-01

## Traceability

- **Stakeholder request**: A real weapons system requires a basic inventory/hotbar — modular, 9 slots, player spawns with a handgun in slot 1 (from EPIC-006 > Stakeholder Request)
- **Epic**: [EPIC-006](../../epics/EPIC-006.md)
- **Requirements addressed**: REQ-006-04, REQ-006-05, REQ-006-06, REQ-006-07, REQ-006-08, REQ-006-09
- **Branch**: `ticket/EPIC-006-02` from `epic/EPIC-006`

## Description

Create `InventoryState`, a `BaseAppState` in `com.fps.inventory` that wraps the `Inventory` data model and handles all hotbar input. This AppState creates an `Inventory` instance on initialization, exposes it via `getInventory()` for other AppStates (WeaponState, HudState) to read, and registers input mappings for hotbar slot switching (keys 1–9 and mouse scroll wheel).

On initialization, the player spawns with a handgun in slot 0 (index 0) and all other slots empty. The active slot starts at 0. Note: the `Handgun` instance used here comes from EPIC-007 — since TICKET-007-01 (Weapon data model) is in the same sprint, TICKET-006-02 can reference `Handgun` directly.

This ticket also updates `Main.java` to register `InventoryState` in the correct position per the AppState registration order: `BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → HudState`.

### Files to create/modify:
- Create: `src/main/java/com/fps/inventory/InventoryState.java`
- Create: `src/test/java/com/fps/inventory/InventoryStateTest.java`
- Modify: `src/main/java/com/fps/core/Main.java` (add InventoryState registration)

## Acceptance Criteria

- [ ] **AC-01**: `InventoryState` extends `BaseAppState` and is in `com.fps.inventory` package (REQ-006-04)
- [ ] **AC-02**: `InventoryState` creates an `Inventory` instance on initialization and provides `getInventory()` for other AppStates (REQ-006-04)
- [ ] **AC-03**: Number keys 1–9 set the active hotbar slot to indices 0–8; input mapping constants `MAPPING_SLOT_1` through `MAPPING_SLOT_9` are `public static final String` (REQ-006-05)
- [ ] **AC-04**: Mouse scroll wheel up cycles active slot forward (wrapping 8→0); scroll down cycles backward (wrapping 0→8); constants `MAPPING_SCROLL_UP` and `MAPPING_SCROLL_DOWN` are declared (REQ-006-06)
- [ ] **AC-05**: On initialization, `inventory.getItem(0)` returns a non-null `Item` with `getType() == ItemType.WEAPON` and `getName() == "Handgun"`; slots 1–8 return `null`; active slot is 0 (REQ-006-07)
- [ ] **AC-06**: `InventoryState` is registered in `Main.simpleInitApp()` after `PlayerControlState` and before any weapon or HUD state (REQ-006-08)
- [ ] **AC-07**: `InventoryState.cleanup()` removes all hotbar-related input mappings; an `INVENTORY_MAPPINGS` array contains all mapping names for bulk cleanup (REQ-006-09)
- [ ] **AC-08**: Structural/reflective tests verify: InventoryState extends BaseAppState, mapping constants exist, INVENTORY_MAPPINGS array exists, Main.java registration order is correct (per KL-005)
- [ ] **AC-09**: DEV has run the application to verify: game launches, number keys switch active slot (observable via logging or future HUD), scroll wheel cycles slots (per KL-015)

## Technical Notes

- Input ownership convention: InventoryState owns all hotbar input mappings — not PlayerInputState. Each domain state owns its input mappings (SA convention).
- `MAPPING_SLOT_1` through `MAPPING_SLOT_9` mapped to `KeyTrigger(KeyInput.KEY_1)` through `KeyTrigger(KeyInput.KEY_9)`.
- `MAPPING_SCROLL_UP` mapped to `MouseAxisTrigger(MouseInput.AXIS_WHEEL, false)` and `MAPPING_SCROLL_DOWN` mapped to `MouseAxisTrigger(MouseInput.AXIS_WHEEL, true)`.
- The Handgun placed in slot 0 during initialization is created as `new Handgun()` — this requires TICKET-007-01 to be complete first (same sprint, dependency chain).
- Registration order in Main.java after this ticket: `BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → ShootingState`. (WeaponState replaces ShootingState in TICKET-007-02; HudState added in TICKET-008-01.)

## Dependencies

- TICKET-006-01 (Item, ItemType, Inventory classes must exist)
- TICKET-007-01 (Handgun class must exist for slot 0 initialization — same sprint)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New AppState with input mappings, registration order change in Main.java
- **SA guidance**: InventoryState wraps Inventory and handles input. Each domain state owns its input mappings. Registration order: BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → HudState. Cleanup must remove all mappings. See ADR-005.
- **SA consulted during implementation**: No — implementation followed existing patterns (BaseAppState lifecycle, input mapping ownership per ADR-005). No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-006-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-006`
- **Ticket branch**: `ticket/EPIC-006-02`
- **Commit prefix**: `[TICKET-006-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Following the established PlayerInputState pattern for input mapping ownership made the implementation straightforward — each domain state owns its mappings, registers them in initialize(), cleans them in cleanup().
- Using an indexed array (`SLOT_MAPPINGS`) for mapping name lookup in onAction() avoids a chain of if/else-if statements and makes the slot selection logic clean and maintainable.
- The INVENTORY_MAPPINGS bulk array pattern (matching PlayerInputState's ALL_MAPPINGS) keeps cleanup consistent and prevents mapping leak.
- Cross-epic dependency worked smoothly — Handgun was available on epic/EPIC-006 via the EPIC-007 sync merge.

### What didn't work / surprised me

- Nothing unexpected — the ticket was well-scoped with clear AC. The existing codebase patterns (BaseAppState lifecycle, structural tests, input mapping constants) provided a clear template.

### For future reference

- InventoryState implements both ActionListener (for discrete key presses) and AnalogListener (for scroll wheel) — this dual-listener pattern is needed when an AppState handles both discrete and continuous input. Future AppStates with mixed input types should follow this pattern.
- Scroll wheel wrapping arithmetic: `(slot + 1) % SLOT_COUNT` for forward, `(slot - 1 + SLOT_COUNT) % SLOT_COUNT` for backward. Standard circular buffer indexing.
- InventoryState.getInventory() is the access point for other AppStates — WeaponState and HudState will call `getState(InventoryState.class).getInventory()`.

### Promoted to KNOWLEDGE.md

- _None_ (patterns already covered by KL-005, KL-010)

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (InventoryState lifecycle, input ownership, registration order — ADR-005)
