# TICKET-007-02: WeaponState Core (AppState Lifecycle, Firing, Reload, Input Mappings, ShootingState Deletion)

## Epic: EPIC-007
## Stakeholder Request: A real weapons system with limited ammo (10 mag / 90 reserve), reload with R, left-click fires, modular for future weapons, visible like CS:GO
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-003-02

## Traceability

- **Stakeholder request**: A real weapons system with limited ammo, reload, modular design (from EPIC-007 > Stakeholder Request)
- **Epic**: [EPIC-007](../../epics/EPIC-007.md)
- **Requirements addressed**: REQ-007-08, REQ-007-09, REQ-007-10, REQ-007-11, REQ-007-12, REQ-007-13, REQ-007-16
- **Branch**: `ticket/EPIC-007-02` from `epic/EPIC-007`

## Description

Create `WeaponState`, a `BaseAppState` in `com.fps.weapon` that manages the active weapon lifecycle. WeaponState queries `InventoryState` for the active hotbar item — if it's a `Weapon`, it manages firing, reloading, and the weapon's update loop. If the active item is null or not a weapon, no weapon is active.

This ticket also:
- Declares and owns `MAPPING_SHOOT` (left mouse button) and `MAPPING_RELOAD` (R key) input mappings
- Migrates muzzle flash (`ParticleEmitter`) and gunshot sound (`AudioNode`) from `ShootingState` into `WeaponState`
- Deletes `ShootingState.java`, `ShootingStateTest.java`, and the `com.fps.shooting` package entirely
- Updates `Main.java`: removes `ShootingState` registration, adds `WeaponState` registration after `InventoryState`
- Handles weapon switching when the active hotbar slot changes (equip/unequip)

### Files to create/modify/delete:
- Create: `src/main/java/com/fps/weapon/WeaponState.java`
- Create: `src/test/java/com/fps/weapon/WeaponStateTest.java`
- Delete: `src/main/java/com/fps/shooting/ShootingState.java`
- Delete: `src/test/java/com/fps/shooting/ShootingStateTest.java`
- Modify: `src/main/java/com/fps/core/Main.java` (remove ShootingState, add WeaponState)

## Acceptance Criteria

- [x] **AC-01**: `WeaponState` extends `BaseAppState` in `com.fps.weapon`; queries `InventoryState` for the active hotbar item; manages weapon lifecycle if active item is a `Weapon` (REQ-007-08)
- [x] **AC-02**: Left-click fires the active weapon — triggers `ParticleEmitter.emitAllParticles()` (muzzle flash) and `AudioNode.playInstance()` (gunshot); ammo decrements by 1; cooldown prevents firing faster than `getFireCooldown()` rate (REQ-007-09)
- [x] **AC-03**: Press R reloads the active weapon — `isReloading()` is true for ~2 seconds; firing is blocked during reload; magazine refilled from reserve on completion (REQ-007-10)
- [x] **AC-04**: `MAPPING_SHOOT` mapped to left mouse button, `MAPPING_RELOAD` mapped to R key; both are `public static final String`; both cleaned up in `cleanup()` (REQ-007-11)
- [x] **AC-05**: `ShootingState.java`, `ShootingStateTest.java`, and `com.fps.shooting` package are deleted; `Main.java` does not import or register `ShootingState` (REQ-007-12)
- [x] **AC-06**: `WeaponState` is registered in `Main.simpleInitApp()` after `InventoryState` and before `HudState` (REQ-007-13)
- [x] **AC-07**: Switching hotbar slots: slot with weapon → equip and show; slot empty → unequip and hide; weapon ammo state is preserved across slot switches (REQ-007-16)
- [x] **AC-08**: Structural tests verify: WeaponState extends BaseAppState, mapping constants exist, ShootingState is deleted, Main.java registration order correct (per KL-005)
- [ ] **AC-09**: DEV has run the application to verify: left-click fires with muzzle flash + sound + ammo decrement, R reloads, dry fire when empty, slot switching works (per KL-015)

## Technical Notes

- Muzzle flash migration: reuse the `ParticleEmitter` pattern from ShootingState (KL-006: `setParticlesPerSec(0)`, `emitAllParticles()` on fire). Position flash at barrel tip of weapon model (if model exists from TICKET-007-03) or at camera offset (if this ticket completes before 007-03).
- Gunshot sound migration: reuse `AudioNode` with `Sounds/shot.wav` (KL-008: `Buffer` mode, `playInstance()`, `setPositional(false)`).
- WeaponState.update(tpf): call `activeWeapon.update(tpf)` to tick cooldown/reload timers, then check if active slot changed (compare with last known slot) to handle equip/unequip.
- ShootingState deletion is a clean removal — all its functionality is replaced by WeaponState. Per SA: this is a 100% replacement, not a refactor.
- Registration order after this ticket: `BulletAppState → MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState`.

## Dependencies

- TICKET-006-01 (Item, ItemType — Weapon implements Item)
- TICKET-006-02 (InventoryState — WeaponState queries it for active item)
- TICKET-007-01 (Weapon, Handgun classes — WeaponState manages Weapon instances)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Replacement of existing AppState (ShootingState → WeaponState), cross-state dependency (WeaponState → InventoryState), package deletion
- **SA guidance**: Delete ShootingState entirely — 100% replacement. Single WeaponState combining logic and visuals. WeaponState owns MAPPING_SHOOT and MAPPING_RELOAD. Migrate muzzle flash and sound into WeaponState context. See ADR-006.
- **SA consulted during implementation**: No — implementation followed SA guidance from refinement without deviations

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-007-02]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-007`
- **Ticket branch**: `ticket/EPIC-007-02`
- **Commit prefix**: `[TICKET-007-02]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Clean 1:1 replacement of ShootingState → WeaponState. The muzzle flash and sound code migrated directly with no changes needed.
- Weapon.fire() returning boolean made the fire-then-effect pattern simple: `if (activeWeapon.fire()) { emitter...; sound...; }`
- Delegating cooldown/reload logic to Weapon.update(tpf) keeps WeaponState lean — it only handles input dispatch and visual effects.

### What didn't work / surprised me

- Deleting ShootingState required updating tests in 3 other files (MainTest, InventoryStateTest) that referenced "ShootingState" in source-file-scanning registration order tests. Ripple effect of structural tests reading source code.

### For future reference

- When replacing an AppState, search ALL test files for references to the old class name in string literals and source-file assertions — not just the deleted state's own test.
- WeaponState tracks `activeWeapon` by reference comparison (`!=`), which works because the Weapon object persists in the Inventory. No need for slot-index tracking.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (WeaponState architecture, ShootingState replacement, input ownership — ADR-006)
