# TICKET-007-01: Weapon Data Model (Abstract Weapon Class, Handgun Concrete Class)

## Epic: EPIC-007
## Stakeholder Request: A real weapons system with limited ammo (10 mag / 90 reserve), reload with R, left-click fires, modular for future weapons, visible like CS:GO
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-003-01

## Traceability

- **Stakeholder request**: A real weapons system with limited ammo, reload, modular design (from EPIC-007 > Stakeholder Request)
- **Epic**: [EPIC-007](../../epics/EPIC-007.md)
- **Requirements addressed**: REQ-007-01, REQ-007-02, REQ-007-03, REQ-007-04, REQ-007-05, REQ-007-06, REQ-007-07, REQ-007-19
- **Branch**: `ticket/EPIC-007-01` from `epic/EPIC-007`

## Description

Create the pure Java weapon data model: the abstract `Weapon` class implementing the `Item` interface, and the concrete `Handgun` class. Both live in `com.fps.weapon` and have zero jME dependencies — they are testable without jME runtime.

`Weapon` uses the Template Method pattern (SA guidance) to provide shared ammo tracking, fire cooldown, and reload state machine logic. Subclasses provide weapon-specific parameters (magazine capacity, reserve ammo, fire cooldown, reload duration) via abstract methods. `Handgun` is the first concrete weapon with: 10-round magazine, 90 reserve, 0.1s fire cooldown, 2.0s reload duration.

Key behaviors: fire() decrements magazine and resets cooldown; startReload() begins the reload timer; update(tpf) ticks timers; reload transfers rounds from reserve (partial mag rounds preserved); canFire() is false when magazine empty (dry fire); canReload() is false when reserve is 0 or magazine is full.

### Files to create:
- `src/main/java/com/fps/weapon/Weapon.java`
- `src/main/java/com/fps/weapon/Handgun.java`
- `src/test/java/com/fps/weapon/WeaponTest.java`
- `src/test/java/com/fps/weapon/HandgunTest.java`

## Acceptance Criteria

- [ ] **AC-01**: `Weapon` is an abstract class in `com.fps.weapon` implementing `Item`; `getType()` returns `ItemType.WEAPON`; abstract methods: `getMagazineCapacity()`, `getMaxReserveAmmo()`, `getFireCooldown()`, `getReloadDuration()`, `getWeaponId()` (REQ-007-01)
- [ ] **AC-02**: `Weapon` provides `getMagazineAmmo()`, `getReserveAmmo()`, `isReloading()`, `getReloadProgress()`, `canFire()`, `canReload()`, `fire()`, `startReload()`, `update(float tpf)` (REQ-007-02)
- [ ] **AC-03**: Reload preserves partial magazine rounds — e.g., 3/10 mag + 80 reserve → reload → 10/10 mag + 73 reserve; 0/10 mag + 5 reserve → reload → 5/10 mag + 0 reserve (REQ-007-03)
- [ ] **AC-04**: `canReload()` returns false when reserve is 0 or magazine is full (REQ-007-04)
- [ ] **AC-05**: `canFire()` returns false when magazine is empty, even if reserve has ammo (dry fire) (REQ-007-05)
- [ ] **AC-06**: `Handgun` extends `Weapon`; `getName()` returns `"Handgun"`; `getMagazineCapacity()` returns 10; `getMaxReserveAmmo()` returns 90; `getFireCooldown()` returns ~0.1f; `getReloadDuration()` returns ~2.0f; all parameters are `public static final` named constants (REQ-007-06)
- [ ] **AC-07**: New `Handgun()` has `getMagazineAmmo() == 10` and `getReserveAmmo() == 90` (REQ-007-07)
- [ ] **AC-08**: Neither `Weapon.java` nor `Handgun.java` contain imports from `com.jme3.*` — pure Java (REQ-007-19)
- [ ] **AC-09**: Structural and behavioral tests verify all of the above (per KL-005). Since these are pure Java classes, direct unit tests (not just reflective) are possible and encouraged.

## Technical Notes

- `Weapon` implements `Item` from `com.fps.inventory` — this creates the cross-package dependency that makes weapons work as inventory items.
- Template Method pattern: `Weapon` defines the algorithm (fire, reload, cooldown), subclasses provide parameters via abstract methods.
- `fire()` should only succeed if `canFire()` is true (magazine > 0, not reloading, cooldown elapsed).
- `startReload()` should only succeed if `canReload()` is true (reserve > 0, magazine not full, not already reloading).
- `update(float tpf)` decrements cooldown timer and reload timer. When reload timer reaches 0, transfer rounds from reserve to magazine.
- Since these classes are pure Java with no jME dependency, direct unit tests can test actual behavior (fire, reload, state transitions) — not just structural/reflective tests. This is the first time we can write real behavioral unit tests.

## Dependencies

- TICKET-006-01 (Item interface and ItemType enum must exist — Weapon implements Item)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New package (`com.fps.weapon`), new domain (weapon system), cross-package dependency (weapon → inventory)
- **SA guidance**: Weapon as abstract class implementing Item — Template Method pattern. Handgun parameters as public static final constants. Pure Java, no jME dependencies. See ADR-006.
- **SA consulted during implementation**: Not needed — implementation followed SA guidance exactly (Template Method pattern, pure Java, abstract class + concrete Handgun).

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-007-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-007`
- **Ticket branch**: `ticket/EPIC-007-01`
- **Commit prefix**: `[TICKET-007-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Template Method pattern was an excellent fit for the weapon data model. The abstract `Weapon` class encapsulates all shared state machine logic (fire, reload, cooldown timers), while concrete subclasses like `Handgun` only provide parameters via abstract methods. Adding a new weapon type requires zero changes to the base class — just implement 6 abstract methods.
- Pure Java (no jME) design enabled real behavioral unit tests for the first time in this project. Unlike prior tickets that relied solely on structural/reflective tests (KL-005), we could directly test fire(), reload state transitions, cooldown mechanics, and partial reload math.
- The `protected Weapon(int magazineAmmo, int reserveAmmo)` constructor design allows the Handgun to start fully loaded via `super(MAGAZINE_CAPACITY, MAX_RESERVE_AMMO)` while still enabling test subclasses with arbitrary initial ammo states.

### What didn't work / surprised me

- Testing partial-reserve reload scenarios (e.g., 0 in magazine, 5 in reserve) is impossible through the Handgun alone because its constructor always starts with 10/90 ammo. Reaching a specific low-reserve state through Handgun requires dozens of fire-reload cycles. The private `TestWeapon` inner class pattern (extending Weapon with custom initial ammo) was the clean solution — avoids reflection and keeps tests readable.

### For future reference

- **TestWeapon pattern for weapon tests**: When testing edge-case ammo states, create a private `TestWeapon extends Weapon` inner class in the test file with a constructor accepting arbitrary `(magAmmo, reserveAmmo)`. This avoids tedious fire-reload cycling and keeps tests deterministic and fast.
- **Weapon constructor is `protected`**: Future weapon subclasses should call `super(initialMag, initialReserve)` in their constructors. The base class handles all state initialization.
- **canFire() checks three conditions**: magazine > 0, not reloading, and cooldownRemaining <= 0. All three must be true. Tests should cover each condition independently.
- **Reload math preserves partial magazines**: `ammoNeeded = capacity - currentMag`, `ammoAvailable = min(ammoNeeded, reserve)`. This handles both "reserve has plenty" and "reserve runs out" cases in a single formula.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (weapon system architecture, Template Method pattern — ADR-006)
