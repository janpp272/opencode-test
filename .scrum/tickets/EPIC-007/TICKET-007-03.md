# TICKET-007-03: Weapon Model and Visual Effects (3D Handgun, Recoil, Reload Animation)

## Epic: EPIC-007
## Stakeholder Request: A real weapons system with limited ammo (10 mag / 90 reserve), reload with R, left-click fires, modular for future weapons, visible like CS:GO
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-003-02

## Traceability

- **Stakeholder request**: A real weapons system — visible like CS:GO (from EPIC-007 > Stakeholder Request)
- **Epic**: [EPIC-007](../../epics/EPIC-007.md)
- **Requirements addressed**: REQ-007-14, REQ-007-15, REQ-007-17, REQ-007-18, REQ-007-20
- **Branch**: `ticket/EPIC-007-03` from `epic/EPIC-007`

## Description

Create a visible 3D handgun model built from basic geometry (boxes/cylinders), positioned in the lower-right viewport like CS:GO. The model follows the camera every frame using the camera-following Node pattern (KL-007). Add visual recoil on fire (kick back and return) and a visual reload animation (drop down and rise up).

Optionally (P3), create a `WeaponModelFactory` class to separate model construction from `WeaponState` lifecycle.

### Files to create/modify:
- Create: `src/main/java/com/fps/weapon/WeaponModelFactory.java` (P3 — recommended by SA)
- Create: `src/test/java/com/fps/weapon/WeaponModelFactoryTest.java`
- Modify: `src/main/java/com/fps/weapon/WeaponState.java` (add model management, recoil, reload animation)

## Acceptance Criteria

- [ ] **AC-01**: A `Node` containing at least 3 child geometries (body, grip, barrel) is attached to the scene; all materials are programmatic `Lighting.j3md` — no `loadTexture()` or `loadModel()` calls (REQ-007-14)
- [ ] **AC-02**: The weapon node is repositioned every frame relative to the camera (forward, below, and to the right) using cam.getLocation(), cam.getDirection(), cam.getUp(), cam.getLeft() (REQ-007-14, KL-007)
- [ ] **AC-03**: Positioning constants (forward offset, downward offset, rightward offset) are `public static final float` with descriptive names (REQ-007-15)
- [ ] **AC-04**: On firing, the weapon model kicks back slightly along the barrel axis and smoothly returns to rest over ~0.1 seconds (REQ-007-17)
- [ ] **AC-05**: During reload, the weapon model drops down and rises back to rest over the reload duration (~2 seconds) (REQ-007-18)
- [ ] **AC-06**: Muzzle flash particle emitter is positioned at the barrel tip of the weapon model (not just camera offset) (integration with TICKET-007-02)
- [ ] **AC-07**: `WeaponModelFactory` exists in `com.fps.weapon` with a method that creates and returns the handgun model Node; `WeaponState` delegates model creation to this factory (REQ-007-20, P3)
- [ ] **AC-08**: Structural tests verify: WeaponModelFactory exists, weapon node has ≥3 children, positioning constants exist, materials use Lighting.j3md (per KL-005, KL-020)
- [ ] **AC-09**: DEV has run the application to verify: weapon visible in lower-right, follows camera, recoil on fire, drop on reload (per KL-015)

## Technical Notes

- Camera-following pattern (KL-007): In WeaponState.update(tpf), compute weapon position as `cam.getLocation() + cam.getDirection() * forward + cam.getLeft() * (-right) + cam.getUp() * (-down)`. Set weapon node local translation and rotation to match camera.
- Recoil: On fire, set a `recoilOffset` (e.g., -0.05f along barrel axis). In update(), lerp back to 0 over ~0.1s. Apply as additional local translation on the weapon node.
- Reload animation: On reload start, set a `reloadOffset` (e.g., -0.3f downward). In update(), lerp back to 0 over the reload duration. Apply as additional local translation.
- Weapon model geometry: body (elongated Box), grip (vertical Box below body), barrel (Cylinder extending forward from body). Use `Lighting.j3md` with dark grey materials (KL-020).
- WeaponModelFactory (P3): Extracts model construction into a separate class. Returns a Node. WeaponState calls `WeaponModelFactory.createHandgunModel(assetManager)`.

## Dependencies

- TICKET-007-02 (WeaponState must exist — this ticket adds visual model management to it)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Weapon model geometry, camera-following positioning, WeaponModelFactory extraction
- **SA guidance**: Camera-following Node pattern per KL-007. Lighting.j3md materials per KL-020. Positioning constants as public static final. WeaponModelFactory for model construction (P3). Single WeaponState combining logic and visuals. See ADR-006.
- **SA consulted during implementation**: No — followed existing SA guidance (KL-007 camera-following, KL-020 Lighting.j3md materials, WeaponModelFactory extraction). No new patterns or libraries introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-007-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-007`
- **Ticket branch**: `ticket/EPIC-007-03`
- **Commit prefix**: `[TICKET-007-03]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- WeaponModelFactory cleanly separates model construction from WeaponState lifecycle — easy to test structurally and swap models later
- KL-007 camera-following pattern integrates naturally with recoil/reload offsets via addLocal() on the computed position
- Recoil and reload animations are simple offset + lerp patterns that require no additional jME animation framework

### What didn't work / surprised me

- Muzzle flash repositioning from fixed camera offsets to barrel-tip required computing the position relative to the weapon model position rather than the camera, which is cleaner but means flash position depends on weapon position calculation order

### For future reference

- When adding animation offsets (recoil, reload), apply them to the computed camera-relative position via addLocal() before setting the node translation — this avoids needing separate child nodes for each animation axis
- Recovery rate = magnitude / desired_duration (e.g., 0.05 / 0.1s = 0.5 units/s for recoil)
- Show/hide weapon model via CullHint.Always / CullHint.Inherit rather than detach/attach to avoid repeated scene graph modifications

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (weapon model geometry, camera-following pattern, WeaponModelFactory — ADR-006)
