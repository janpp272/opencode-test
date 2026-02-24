# TICKET-014-03: Tracer Visuals — TracerControl & TracerFactory

## Epic: EPIC-014
## Stakeholder Request: Shooting should have a visual tracer (CS:GO style) — small elongated box from muzzle to hit point
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-007-01

## Traceability

- **Stakeholder request**: Add a working weapon system with real hitscan damage, NPC health, tracer visuals, and NPC death animation
- **Epic**: [EPIC-014](../../epics/EPIC-014.md)
- **Requirements addressed**: REQ-014-09, REQ-014-10, REQ-014-11, REQ-014-12
- **Branch**: `ticket/EPIC-014-03` from `epic/EPIC-014`

## Description

Create `TracerControl` in `com.fps.weapon` extending `AbstractControl`. It is attached to a small elongated Box geometry (~0.05 × 0.05 × 0.2 units) with an `Unshaded.j3md` yellow or white material. The tracer lerps from the muzzle position to the hit point over a short duration, then self-removes via `removeFromParent()`. A `MAX_LIFETIME` failsafe ensures removal even if lerp doesn't complete.

Create `TracerFactory` (or a static factory method) in `com.fps.weapon` that creates the tracer Geometry with TracerControl attached, ready for scene-graph attachment.

Wire tracer spawning into `WeaponState`: on every fire event, spawn a tracer from the weapon muzzle position to the hit point (or max-range point if nothing hit). The tracer is attached to `rootNode`.

## Acceptance Criteria

- [x] **AC-01**: `TracerControl` exists in `com.fps.weapon`, extends `AbstractControl`
- [x] **AC-02**: TracerControl is attached to a Box geometry (~0.05 × 0.05 × 0.2) with `Unshaded.j3md` material (yellow or white)
- [x] **AC-03**: TracerControl lerps from muzzle position to hit point, then calls `removeFromParent()`
- [x] **AC-04**: TracerControl has a `MAX_LIFETIME` failsafe constant; if exceeded, the tracer is forcibly removed
- [x] **AC-05**: `TracerFactory` class or static factory method exists in `com.fps.weapon`, returns a Spatial with TracerControl attached
- [x] **AC-06**: When the player fires, a tracer is spawned regardless of what was hit (enemy, world geometry, or nothing) and attached to rootNode
- [x] **AC-07**: Structural tests verify: TracerControl exists, extends AbstractControl, Box geometry usage, Unshaded material, MAX_LIFETIME constant, lerp logic, removeFromParent(), TracerFactory returns Spatial with TracerControl
- [x] **AC-08**: `./gradlew check` passes and the application launches without errors via `cd game && ./run.sh`

## Technical Notes

- Use `Unshaded.j3md` for the tracer — it's a flat-color visual effect, not a lit 3D object (per KL-020/KL-022).
- The lerp speed should make the tracer travel quickly (CS:GO-style instant feel) — DEV decides the exact speed/duration.
- `TracerControl.controlUpdate(float tpf)` drives the lerp — this is displacement-based, so tpf scaling IS correct here (unlike `setWalkDirection()` per KL-018).
- The muzzle position can be obtained from the existing weapon model offset logic in WeaponState.
- `removeFromParent()` is the standard jME self-cleanup pattern for temporary scene-graph objects.

## Dependencies

- **TICKET-014-01** (hit detection — provides hit point and max-range point for tracer endpoints)

## SA Consultation Record

- **SA consulted at refinement**: Yes (epic-level)
- **Consultation trigger**: New visual effect control (TracerControl)
- **SA guidance**: Box geometry with Unshaded material. MAX_LIFETIME failsafe on all self-removing controls. Factory pattern for tracer creation. No particle emitter needed — simple geometry lerp is sufficient.
- **SA consulted during implementation**: No — implementation followed existing SA guidance (ADR-010 Decision 5, KL-020). No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-014-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-014`
- **Ticket branch**: `ticket/EPIC-014-03`
- **Commit prefix**: `[TICKET-014-03]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The factory pattern (TracerFactory) cleanly separates tracer creation (Box + Unshaded material + TracerControl) from the spawning logic in WeaponState. WeaponState only needs one line to create a tracer.
- Reusing the existing camera-relative offset constants (WEAPON_FORWARD_OFFSET, WEAPON_DOWN_OFFSET, WEAPON_RIGHT_OFFSET) for muzzle position calculation kept the muzzle-to-tracer alignment consistent with the weapon model position.
- The `interpolateLocal(start, end, t)` method on Vector3f provided clean lerp without needing manual component math.

### What didn't work / surprised me

- Nothing significant surprised me. The implementation was straightforward because the architecture (ADR-010 Decision 5) and material guidance (KL-020) were well-specified.

### For future reference

- Tracer speed is set at 2000 units/sec, which gives near-instant travel for typical engagement distances (<50 units). If future weapons need slower-moving projectiles (rockets, grenades), the speed could be parameterized as a TracerControl constructor parameter.
- TracerFactory returns Spatial (not Geometry) as the public API type — this follows KL-025 guidance and allows future changes to the tracer's internal structure without breaking callers.
- The MAX_LIFETIME failsafe (2.0f seconds) is generous relative to typical tracer travel time (~0.1s for 200 units). This ensures cleanup even for extreme max-range shots (200 units / 2000 speed = 0.1s).

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (epic-level — tracer visual approach, Box + Unshaded, failsafe)
