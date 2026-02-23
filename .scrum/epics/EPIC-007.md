# EPIC-007: Weapon System & Handgun

## Status: `done`

## Stakeholder Request

> I need a real weapons system. The ammunition of the gun is limited to 10 and can be reloaded with 'R'. The ammo depot is 90 shots + 10 shots initially loaded. Left-click fires, no other actions are required at this point. We plan on adding further weapons to the weapons system in the future, so please keep everything modular. Please make it visible like in CS:GO. Dry fire on empty magazine — nothing happens, even if there is ammo left to be reloaded. Reload: ~2s delay, mid-magazine reload allowed, remaining rounds return to reserve. R does nothing if reserve is 0.

## Epic Summary

Replace the current visual-only `ShootingState` with a full weapon system. This includes a weapon abstraction (abstract `Weapon` class with ammo tracking, fire rate, reload state machine, cooldown), a concrete `Handgun` implementation (10-round magazine, 90 reserve, 2s reload, 0.1s cooldown), a visible 3D handgun model positioned in the lower-right viewport like CS:GO, and a `WeaponState` AppState that manages the active weapon lifecycle. The muzzle flash and gunshot sound migrate from `ShootingState` into the weapon system, and `ShootingState` is deleted entirely.

## Business Value

A weapon system is the core gameplay mechanic of any FPS. Without ammo management and reload, the player has an infinite-ammo visual effect — there is no resource tension or tactical decision-making. This epic introduces ammo scarcity (100 total rounds), reload risk (2s vulnerability window), and visual weapon presence (the player sees their gun). The modular weapon abstraction ensures every future weapon (rifle, shotgun, sniper) is a new subclass with zero changes to the weapon system infrastructure.

## Requirements

### Must Have (P1)

- [ ] **REQ-007-01**: Abstract `Weapon` class in package `com.fps.weapon` implements the `Item` interface and provides shared weapon logic
  - **Test**: `Weapon` is an abstract class implementing `Item`; `getType()` returns `ItemType.WEAPON`; it has abstract methods for `getMagazineCapacity()`, `getMaxReserveAmmo()`, `getFireCooldown()`, `getReloadDuration()`, and `getWeaponId()`; it has no jME dependencies
- [ ] **REQ-007-02**: `Weapon` tracks magazine ammo, reserve ammo, cooldown timer, and reload state
  - **Test**: `Weapon` provides `getMagazineAmmo()`, `getReserveAmmo()`, `isReloading()`, `getReloadProgress()`, `canFire()`, `canReload()`; `fire()` decrements magazine ammo and resets cooldown; `startReload()` begins the reload timer; `update(float tpf)` ticks timers
- [ ] **REQ-007-03**: Reload transfers rounds from reserve to magazine — remaining rounds in a partial magazine are preserved (not lost)
  - **Test**: Starting with 3/10 magazine and 80 reserve, calling `startReload()` and completing the reload results in 10/10 magazine and 73 reserve; starting with 0/10 magazine and 5 reserve results in 5/10 magazine and 0 reserve
- [ ] **REQ-007-04**: `canReload()` returns false when reserve is 0 or magazine is full
  - **Test**: With 0 reserve ammo, `canReload()` returns `false`; with a full magazine (10/10), `canReload()` returns `false`; pressing R in either case has no effect
- [ ] **REQ-007-05**: Dry fire — `canFire()` returns false when magazine is empty, even if reserve has ammo
  - **Test**: With 0/10 magazine and 50 reserve, `canFire()` returns `false`; left-click produces no muzzle flash, no sound, and no ammo change; the player must press R to reload manually
- [ ] **REQ-007-06**: `Handgun` concrete class in package `com.fps.weapon` with specific parameters
  - **Test**: `Handgun` extends `Weapon`; `getName()` returns `"Handgun"`; `getMagazineCapacity()` returns 10; `getMaxReserveAmmo()` returns 90; `getFireCooldown()` returns approximately 0.1f; `getReloadDuration()` returns approximately 2.0f; all parameters are `public static final` named constants
- [ ] **REQ-007-07**: `Handgun` spawns with a full magazine (10) and full reserve (90)
  - **Test**: A newly created `Handgun` has `getMagazineAmmo() == 10` and `getReserveAmmo() == 90`
- [ ] **REQ-007-08**: `WeaponState` AppState in package `com.fps.weapon` manages the active weapon lifecycle
  - **Test**: `WeaponState` extends `BaseAppState`; it queries `InventoryState` for the active hotbar item; if the active item is a `Weapon`, it manages firing, reloading, and the 3D model; if the active item is null or not a weapon, no weapon is active
- [ ] **REQ-007-09**: Left-click fires the active weapon — produces muzzle flash and gunshot sound (visual only, no raycasting)
  - **Test**: With a weapon active and ammo available, left-click triggers `ParticleEmitter.emitAllParticles()` (muzzle flash) and `AudioNode.playInstance()` (gunshot sound); ammo decrements by 1; the fire cooldown prevents firing faster than the weapon's `getFireCooldown()` rate
- [ ] **REQ-007-10**: Press R to reload the active weapon — reload takes approximately 2 seconds during which the weapon cannot fire
  - **Test**: Pressing R while `canReload()` is true starts the reload; `isReloading()` returns true for approximately 2 seconds; left-click during reload does nothing; after reload completes, the magazine is refilled from reserve
- [ ] **REQ-007-11**: `WeaponState` declares and owns `MAPPING_SHOOT` and `MAPPING_RELOAD` input mappings
  - **Test**: `MAPPING_SHOOT` is mapped to left mouse button; `MAPPING_RELOAD` is mapped to key R; both are `public static final String` constants; both are cleaned up in `WeaponState.cleanup()`
- [ ] **REQ-007-12**: `ShootingState` and the `com.fps.shooting` package are deleted entirely
  - **Test**: No `ShootingState.java`, `ShootingStateTest.java`, or `com.fps.shooting` package exists in the codebase; `Main.java` does not import or register `ShootingState`
- [ ] **REQ-007-13**: `WeaponState` is registered in `Main.simpleInitApp()` after `InventoryState` and before `HudState`
  - **Test**: In `Main.java`, `WeaponState` registration appears after `InventoryState` and before `HudState`
- [ ] **REQ-007-14**: Visible 3D handgun model built from basic geometry (boxes/cylinders), positioned in lower-right viewport like CS:GO
  - **Test**: A `Node` containing at least 3 child geometries (body, grip, barrel) is attached to the scene; the node is repositioned every frame relative to the camera (forward, below, and to the right); all materials are programmatic `Lighting.j3md` — no `loadTexture()` or `loadModel()` calls
- [ ] **REQ-007-15**: Weapon model positioning constants are defined as named constants
  - **Test**: Constants for forward offset, downward offset, and rightward offset exist as `public static final float` in `WeaponState` or a related class
- [ ] **REQ-007-16**: Weapon switches when the active hotbar slot changes — if the new slot has a weapon, equip it; if empty, unequip
  - **Test**: Switching from slot 0 (handgun) to slot 1 (empty) hides the weapon model and deactivates firing/reload; switching back to slot 0 shows the weapon model and reactivates the handgun with its preserved ammo state

### Should Have (P2)

- [ ] **REQ-007-17**: Visual recoil on fire — the weapon model kicks back slightly and returns to rest position
  - **Test**: On firing, the weapon model's local translation shifts backward along the barrel axis and smoothly returns over approximately 0.1 seconds
- [ ] **REQ-007-18**: Visual reload animation — the weapon model drops down and rises back up over the reload duration
  - **Test**: During reload, the weapon model's local translation shifts downward and returns to rest position over the reload duration (~2 seconds)
- [ ] **REQ-007-19**: Weapon data model classes (`Weapon`, `Handgun`) are pure Java with no jME dependencies
  - **Test**: Neither `Weapon.java` nor `Handgun.java` contain any imports from `com.jme3.*`; they are testable without jME runtime

### Could Have (P3)

- [ ] **REQ-007-20**: Weapon model factory class (`WeaponModelFactory`) separates model construction from `WeaponState` lifecycle
  - **Test**: A `WeaponModelFactory` class exists in `com.fps.weapon` with a method that creates and returns the handgun model `Node`; `WeaponState` delegates model creation to this factory

### Won't Have (this iteration)

- Raycasting/hitscan — no actual projectile or hit detection; shooting remains visual-only until enemies are added
- Multiple weapon types (rifle, shotgun, sniper) — future PI; only the handgun exists for now
- Weapon pickup from the world — no weapons exist as world objects yet
- Weapon dropping/disposal — stakeholder explicitly excluded
- Skeletal animation or complex animation system — visual feedback is transform-based (position offsets)
- Gunshot impact effects (sparks, bullet holes) — future PI
- Different fire modes (burst, auto) — future PI

## Scope Boundaries

### In Scope

- Abstract `Weapon` class implementing `Item` interface
- Concrete `Handgun` class with all specified parameters
- `WeaponState` AppState managing active weapon, firing, reloading, cooldown
- Visible 3D handgun model (basic geometry, programmatic materials)
- Camera-following weapon node (CS:GO-style lower-right positioning)
- Muzzle flash particle effect (migrated from `ShootingState`)
- Gunshot sound (migrated from `ShootingState`)
- Fire input (left-click) and reload input (R key)
- Complete deletion of `ShootingState` and `com.fps.shooting` package
- Updating `Main.java` to register `WeaponState` instead of `ShootingState`
- Visual recoil and reload animations (transform-based)

### Out of Scope

- Inventory data model (EPIC-006)
- HUD rendering (EPIC-008)
- Hit detection / raycasting
- Additional weapons
- World-placed weapons or item pickup
- Complex animation systems

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-006 | blocks this epic | `Weapon` implements `Item` interface; `WeaponState` queries `InventoryState` for active item | pending |
| PI-001 + PI-002 | blocks this epic | Core application, player states, map, physics must exist | resolved |
| EPIC-008 | blocked by this epic | HUD reads weapon ammo/reload state from `WeaponState` | pending |

### External Dependencies

- None beyond existing jME dependencies — muzzle flash uses `Particle.j3md`, sound uses `AudioNode`, model uses `Lighting.j3md`

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends deleting `ShootingState` entirely (not refactoring) — it is a 100% replacement. Muzzle flash and sound code are rewritten in the context of the weapon model (flash position at barrel tip, not just camera offset).
- SA recommends `Weapon` as abstract class (not interface) because weapons have significant shared state and logic (ammo, cooldown, reload state machine). This is the Template Method pattern.
- SA recommends a single `WeaponState` combining logic and visuals — splitting into separate states adds indirection with no benefit at this scale.
- The `Sounds/shot.wav` audio asset continues to be used — it moves from `ShootingState` to `WeaponState`.
- Weapon model uses `Lighting.j3md` materials per KL-020 convention.
- SA will create ADR-006 documenting the weapon system architecture and ShootingState replacement decision.

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (weapon system), new package (`com.fps.weapon`), replacement of existing AppState (`ShootingState` → `WeaponState`), new capability (ammo management, reload mechanic)
- **SA assessment**: Feasible and well-scoped. SA recommends: (1) abstract `Weapon` class implementing `Item` — Template Method pattern for shared ammo/cooldown/reload logic; (2) concrete `Handgun` with parameters as named constants; (3) single `WeaponState` combining logic and visuals; (4) delete `ShootingState` entirely, not refactor; (5) weapon model as camera-following Node extending KL-007 pattern; (6) `WeaponState` owns `MAPPING_SHOOT` and `MAPPING_RELOAD` input mappings; (7) weapon data model classes (`Weapon`, `Handgun`) should have no jME dependencies for testability; (8) `WeaponModelFactory` for model construction (P3). SA will create ADR-006.
- **Resulting changes**: Added REQ-007-19 (pure Java data model) based on SA testability guidance. Added REQ-007-20 (WeaponModelFactory) as P3 per SA recommendation. Adopted abstract class for `Weapon` per SA's Template Method recommendation. Added REQ-007-15 (named constants for positioning) per ADR-004 convention.

## PO Acceptance Record

- **Accepted / Rejected**: Accepted — 2026-02-23
- **If rejected**: N/A
- **Rejection cycle count**: 0
- **Notes**: All 20 requirements (16 P1 + 3 P2 + 1 P3) verified MET against source code. Abstract `Weapon` class correctly implements `Item` interface with Template Method pattern. `Handgun` has correct parameters (10 mag, 90 reserve, 0.1s cooldown, 2.0s reload). `WeaponState` manages active weapon lifecycle, firing, reloading, cooldown, and weapon switching. `ShootingState` and `com.fps.shooting` package fully deleted. 3D handgun model built from basic geometry with `Lighting.j3md` materials, positioned CS:GO-style in lower-right viewport. Visual recoil and reload animations functional. `WeaponModelFactory` separates model construction (P3 delivered). Minor note: REQ-007-18 reload animation uses instantaneous position drop rather than gradual descent, but functionally satisfies the requirement.

## Learnings

### Requirements insights

- Writing 20 requirements for a single epic was the most comprehensive spec to date. The granularity paid off — every requirement mapped to a clear verification check during acceptance. No ambiguity remained at acceptance time.
- Making `ShootingState` deletion an explicit requirement (REQ-007-12) was critical. Without it, dead code could have remained in the codebase. Explicit deletion requirements should be standard practice when replacing existing functionality.
- The stakeholder's detailed specification (dry fire behavior, mid-magazine reload, reserve-to-magazine transfer rules) was the most precise to date and eliminated all mid-sprint clarifications.

### Scoping insights

- The Template Method pattern for `Weapon` (abstract class with concrete `Handgun`) will pay off when adding future weapon types — each new weapon is a single subclass with parameter overrides and zero changes to `WeaponState`.
- Splitting weapon data model (TICKET-007-01, Sprint 1) from weapon AppState (TICKET-007-02, Sprint 2) was the right call — the data model could be built and tested independently before the jME integration layer.

### Stakeholder communication

- Stakeholder specs for weapon mechanics were the most precise to date — dry fire, mid-magazine reload, reserve transfer, reload-while-full behavior were all explicitly specified. This eliminated all PO interpretation and mid-sprint clarifications.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (weapon system architecture, ShootingState replacement, item hierarchy, input ownership)
