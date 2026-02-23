# TICKET-006-01: Item Data Model (Item Interface, ItemType Enum, Inventory Class)

## Epic: EPIC-006
## Stakeholder Request: A real weapons system requires a basic inventory/hotbar — modular, 9 slots, player spawns with a handgun in slot 1
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-003-01

## Traceability

- **Stakeholder request**: A real weapons system requires a basic inventory/hotbar — modular, 9 slots, player spawns with a handgun in slot 1 (from EPIC-006 > Stakeholder Request)
- **Epic**: [EPIC-006](../../epics/EPIC-006.md)
- **Requirements addressed**: REQ-006-01, REQ-006-02, REQ-006-03, REQ-006-10
- **Branch**: `ticket/EPIC-006-01` from `epic/EPIC-006`

## Description

Create the pure Java data model for the inventory system: the `Item` interface, the `ItemType` enum, and the `Inventory` container class. All three classes live in `com.fps.inventory` and have zero jME dependencies — they are testable without the jME runtime. This is the foundation that `InventoryState` (TICKET-006-02), the weapon system (EPIC-007), and the HUD (EPIC-008) all build upon.

`Item` is an interface (not abstract class) per SA guidance — this avoids the single-inheritance constraint since weapons need to extend abstract `Weapon` and implement `Item` simultaneously. `ItemType` is a simple enum for categorization. `Inventory` is a 9-slot container with active-slot tracking.

### Files to create:
- `src/main/java/com/fps/inventory/Item.java`
- `src/main/java/com/fps/inventory/ItemType.java`
- `src/main/java/com/fps/inventory/Inventory.java`
- `src/test/java/com/fps/inventory/ItemTest.java`
- `src/test/java/com/fps/inventory/ItemTypeTest.java`
- `src/test/java/com/fps/inventory/InventoryTest.java`

## Acceptance Criteria

- [ ] **AC-01**: `Item` is an interface (not a class) in `com.fps.inventory` with `getName()` returning `String` and `getType()` returning `ItemType` (REQ-006-01)
- [ ] **AC-02**: `ItemType` is an enum in `com.fps.inventory` with at least `WEAPON` as a value (REQ-006-02)
- [ ] **AC-03**: `Inventory` is a class in `com.fps.inventory` with a 9-element hotbar (slots 0–8) supporting `getItem(int)`, `setItem(int, Item)`, `getActiveItem()`, `getActiveSlot()`, `setActiveSlot(int)` (REQ-006-03)
- [ ] **AC-04**: Slots can be `null` (empty); `getItem()` on an unoccupied slot returns `null`
- [ ] **AC-05**: None of `Item.java`, `ItemType.java`, or `Inventory.java` contain any imports from `com.jme3.*` — they are pure Java (REQ-006-10)
- [ ] **AC-06**: Structural/reflective tests verify: Item is an interface, ItemType is an enum with WEAPON, Inventory has all required methods, no jME imports in any source file (per KL-005)

## Technical Notes

- `Item` is an interface per SA guidance (ADR-005) — do NOT make it an abstract class. Weapons will extend abstract `Weapon` class AND implement `Item`.
- `Inventory` should default `activeSlot` to 0 on construction.
- `setActiveSlot(int)` should validate the slot index (0–8).
- Per KL-005, all tests should be structural/reflective — no jME runtime required.

## Dependencies

- None — pure Java, no dependencies on other tickets or jME subsystems

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New package (`com.fps.inventory`), new domain (inventory system)
- **SA guidance**: Item as interface (not abstract class) to avoid single-inheritance constraint. ItemType enum for categorization. Inventory as pure Java container — no jME dependencies. New package `com.fps.inventory`. See ADR-005.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-006-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-006`
- **Ticket branch**: `ticket/EPIC-006-01`
- **Commit prefix**: `[TICKET-006-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Pure Java data model with zero jME dependencies is trivially testable — no headless/structural workarounds needed. Both reflective (structural) and direct behavioral tests work cleanly since there's no jME runtime to avoid.
- Making Item an interface was straightforward and the StubItem pattern in tests proves the interface works for composition (future weapons will extend Weapon AND implement Item).
- Slot validation via IllegalArgumentException follows standard Java conventions and is easy to test with assertThrows.

### What didn't work / surprised me

- Nothing surprising — this was a clean, well-scoped 3-point ticket. The pure Java scope made it very predictable.

### For future reference

- When testing interfaces, a private static StubItem inner class in the test is cleaner than mocking frameworks — keeps the test self-contained with no extra dependencies.
- Source-level "no jME imports" tests using `Files.readString()` and checking for `com.jme3` provide an extra safety net beyond just structural reflection. This pattern should be reused for any pure-Java module.
- The SLOT_COUNT constant (public static final int = 9) makes the Inventory extensible if slot count needs to change later.

### Promoted to KNOWLEDGE.md

- _None_ (learnings are ticket-specific, not broadly applicable yet)

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (inventory data model architecture — ADR-005)
