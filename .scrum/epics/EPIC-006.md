# EPIC-006: Inventory & Hotbar System

## Status: `done`

## Stakeholder Request

> I need a real weapons system. For that we first require a basic inventory, let's stick with a hotbar for now. The player spawns with a handgun, for now there are no other items to add to the inventory and no way to dispose of items. We plan on adding further weapons to the weapons system in the future and also other items that can appear in the inventory, so please keep everything modular. We show 9 slots, the first is occupied by the gun, all others remain empty for now and serve as placeholders.

## Epic Summary

Introduce a generic inventory and hotbar system that is not weapon-specific. The inventory provides a data model for items (interface-based, extensible to any item type), a 9-slot hotbar where items can be assigned to slots, and an AppState that manages the hotbar and handles slot-switching input. The player spawns with a handgun in slot 1 and empty slots 2-9. This is the foundation that the weapon system (EPIC-007) and future item types (grenades, health packs, equipment) build on.

## Business Value

An inventory system is the prerequisite for any item-based gameplay. Without it, the player can only have a single hardcoded weapon with no mechanism for switching, carrying, or managing items. This epic establishes the generic infrastructure: the `Item` interface defines what any item is, the `Inventory` class provides the container, and the hotbar gives the player a way to organize and select items. Every future item system — weapons, consumables, equipment — plugs into this foundation without modification to the inventory code.

## Requirements

### Must Have (P1)

- [ ] **REQ-006-01**: `Item` interface in package `com.fps.inventory` defines the contract for all inventory items
  - **Test**: `Item` is an interface (not a class) with `getName()` returning `String` and `getType()` returning `ItemType`; it has no jME dependencies (no imports from `com.jme3.*`)
- [ ] **REQ-006-02**: `ItemType` enum in package `com.fps.inventory` categorizes items
  - **Test**: `ItemType` is an enum with at least `WEAPON` as a value; additional values (e.g., `CONSUMABLE`, `EQUIPMENT`) may be present for forward compatibility
- [ ] **REQ-006-03**: `Inventory` class in package `com.fps.inventory` manages a 9-slot hotbar
  - **Test**: `Inventory` has a 9-element hotbar (slots 0-8); supports `getItem(int slot)`, `setItem(int slot, Item item)`, `getActiveItem()`, `getActiveSlot()`, `setActiveSlot(int slot)`; slots can be `null` (empty); `Inventory` has no jME dependencies
- [ ] **REQ-006-04**: `InventoryState` AppState in package `com.fps.inventory` manages the inventory lifecycle and hotbar input
  - **Test**: `InventoryState` extends `BaseAppState`; creates an `Inventory` instance on initialization; provides `getInventory()` for other AppStates to access
- [ ] **REQ-006-05**: Hotbar slot switching via number keys 1-9
  - **Test**: Pressing keys 1 through 9 sets the active hotbar slot to 0 through 8 respectively; input mapping constants `MAPPING_SLOT_1` through `MAPPING_SLOT_9` are declared as `public static final String` in `InventoryState`
- [ ] **REQ-006-06**: Hotbar slot switching via mouse scroll wheel
  - **Test**: Scrolling the mouse wheel up cycles the active slot forward (wrapping from 8 to 0); scrolling down cycles backward (wrapping from 0 to 8); input mapping constants `MAPPING_SCROLL_UP` and `MAPPING_SCROLL_DOWN` are declared in `InventoryState`
- [ ] **REQ-006-07**: Player spawns with a handgun in hotbar slot 1 (index 0) and all other slots empty
  - **Test**: On initialization, `inventory.getItem(0)` returns a non-null `Item` with `getType() == ItemType.WEAPON` and `getName()` returning `"Handgun"`; `inventory.getItem(1)` through `inventory.getItem(8)` return `null`; `inventory.getActiveSlot()` returns `0`
- [ ] **REQ-006-08**: `InventoryState` is registered in `Main.simpleInitApp()` after `PlayerControlState` and before `WeaponState`
  - **Test**: In `Main.java`, `InventoryState` registration appears after `PlayerControlState` and before any weapon or HUD state registration
- [ ] **REQ-006-09**: `InventoryState` cleans up all input mappings in `cleanup()`
  - **Test**: `InventoryState.cleanup()` removes all hotbar-related input mappings from the InputManager; an `INVENTORY_MAPPINGS` array constant contains all mapping names for bulk cleanup

### Should Have (P2)

- [ ] **REQ-006-10**: Inventory data model classes (`Item`, `ItemType`, `Inventory`) are pure Java with no jME dependencies
  - **Test**: None of `Item.java`, `ItemType.java`, or `Inventory.java` contain any imports from `com.jme3.*`; they are testable without jME runtime

### Could Have (P3)

_None for this epic._

### Won't Have (this iteration)

- Item disposal/dropping — the stakeholder explicitly stated "no way to dispose of items" for now
- Item pickup from the world — no items exist in the game world yet
- Inventory UI beyond the hotbar (no grid inventory, no drag-and-drop)
- Item stacking (e.g., multiple grenades in one slot) — future PI
- Persistent inventory (save/load) — future PI

## Scope Boundaries

### In Scope

- `Item` interface definition
- `ItemType` enum
- `Inventory` container class with 9-slot hotbar
- `InventoryState` AppState with hotbar input handling
- Input mappings for slot switching (keys 1-9, scroll wheel)
- Initial inventory setup (handgun in slot 0)
- Updating `Main.java` registration order to include `InventoryState`

### Out of Scope

- Weapon mechanics (ammo, firing, reloading) — EPIC-007
- Weapon 3D model — EPIC-007
- HUD rendering of the hotbar — EPIC-008
- Any item types beyond what EPIC-007 provides (the handgun)
- ShootingState deletion — EPIC-007 handles this

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| PI-001 + PI-002 | blocks this epic | Core application, player states, map must exist | resolved |
| EPIC-007 | blocked by this epic | Weapon system needs `Item` interface and `Inventory` to function | pending |
| EPIC-008 | blocked by this epic | HUD needs `Inventory` to display hotbar slots | pending |

### External Dependencies

- None — pure Java data model with jME AppState wrapper

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends `Item` as an interface (not abstract class) to avoid Java single-inheritance constraint — weapons need to extend an abstract `Weapon` class and implement `Item` simultaneously.
- SA recommends `Inventory` as a plain container class (not an AppState) wrapped by `InventoryState` — separation of data model from jME lifecycle.
- The `Handgun` instance placed in slot 0 during initialization is created by the weapon system (EPIC-007). `InventoryState` calls into `WeaponState` or receives the `Handgun` via a setup method. The exact integration pattern is determined during EPIC-007 refinement.
- Input ownership convention: each domain state declares and cleans up its own input mappings. `InventoryState` owns hotbar input, not `PlayerInputState`.

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (inventory system), new package (`com.fps.inventory`), new capability (item management)
- **SA assessment**: Feasible and well-scoped. SA recommends: (1) `Item` as interface, not abstract class — avoids single-inheritance constraint; (2) `ItemType` enum for categorization; (3) `Inventory` as pure Java container with no jME dependencies; (4) `InventoryState` wraps `Inventory` and handles input; (5) new package `com.fps.inventory` — inventory is a distinct domain, not part of `com.fps.player`; (6) each domain state owns its input mappings (hotbar input belongs to `InventoryState`); (7) null slots represent empty positions. SA will create ADR-005 for the inventory data model architecture.
- **Resulting changes**: Added REQ-006-10 (pure Java data model, no jME dependencies) based on SA guidance for testability. Adopted interface-based `Item` design per SA recommendation. Added explicit input mapping cleanup requirement (REQ-006-09) per SA convention guidance.

## PO Acceptance Record

- **Accepted / Rejected**: Accepted — 2026-02-23
- **If rejected**: N/A
- **Rejection cycle count**: 0
- **Notes**: All 10 requirements (9 P1 + 1 P2) verified MET against source code. `Item` interface, `ItemType` enum, and `Inventory` class are pure Java with zero jME dependencies. `InventoryState` correctly manages hotbar input (keys 1-9, scroll wheel with wrapping), spawns Handgun in slot 0, and cleans up all mappings. Registration order in `Main.java` is correct.

## Learnings

### Requirements insights

- Writing explicit test criteria for each requirement (e.g., "Item is an interface, not a class") made acceptance verification unambiguous — every requirement could be verified by reading the source code directly.
- REQ-006-07's coupling to EPIC-007 (placing a `Handgun` instance) created a cross-epic dependency within the same sprint. This was anticipated during planning and resolved via epic branch syncs, but future PIs should consider whether such coupling warrants merging the data model tickets.

### Scoping insights

- Scoping the inventory as generic (Item interface, not weapon-specific) paid off — the `InventoryState` has no awareness of weapons and will require zero changes when non-weapon items are added in future PIs.
- The 9-slot hotbar with only 1 item feels sparse in the current prototype, but establishes the infrastructure for future content without rework.

### Stakeholder communication

- Stakeholder decisions on inventory scope were clear and complete — no mid-sprint clarifications needed. The Q&A session before epic creation resolved all ambiguity upfront.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (inventory architecture, item data model, package structure, input ownership)
