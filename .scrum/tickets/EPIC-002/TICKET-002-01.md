# TICKET-002-01: WorldState AppState with Ground Plane, Lighting, and Scene Objects

## Epic: EPIC-002
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `backlog`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-002

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-002](../../epics/EPIC-002.md)
- **Requirements addressed**: REQ-002-01, REQ-002-02, REQ-002-11, REQ-002-13, REQ-002-14
- **Branch**: `ticket/EPIC-002-01` from `epic/EPIC-002`

## Description

Create the `WorldState` AppState in the `com.fps.world` package. This state sets up the visible 3D world: a flat ground plane (minimum 100x100 units) with placeholder visuals, ambient lighting so objects are clearly visible, a sky color (replacing the default background), and a few placeholder objects (colored boxes or pillars) for spatial reference. This provides the environment in which the player will move and shoot.

## Acceptance Criteria

- [ ] **AC-01**: `WorldState` class exists at `src/main/java/com/fps/world/WorldState.java` and extends `BaseAppState`
- [ ] **AC-02**: A flat ground plane is rendered (visible flat surface, minimum 100x100 units)
- [ ] **AC-03**: Ambient lighting exists — objects are clearly visible, not rendered as black silhouettes
- [ ] **AC-04**: The viewport background shows a color or gradient instead of the engine default (sky color)
- [ ] **AC-05**: At least 3 placeholder objects (colored boxes or pillars) are visible on the ground plane, providing spatial reference
- [ ] **AC-06**: `WorldState` is registered with the application in `Main.simpleInitApp()`
- [ ] **AC-07**: Walking in any direction for 10+ seconds at normal speed does not reach the ground plane edge

## Technical Notes

- Ground plane: A `Box` or `Quad` geometry with a solid color material, attached to `rootNode`.
- Lighting: `AmbientLight` and optionally a `DirectionalLight` for better visual quality.
- Sky color: `viewPort.setBackgroundColor(ColorRGBA)` — simple and effective.
- Placeholder objects: A few `Box` geometries with different `ColorRGBA` materials placed at various positions on the ground.
- SA guidance: AppStates initialize in registration order. WorldState should be registered first (before player states).
- P3 items (sky color, placeholder objects) are included because they are trivial to implement within the same AppState and provide value for testing movement.

## Dependencies

- TICKET-001-02 (needs Main.java / SimpleApplication to attach AppState to)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New AppState pattern, new package (com.fps.world)
- **SA guidance**: WorldState should be registered first before player states. Use BaseAppState. Ground plane, lighting, sky, and reference objects are all scene setup within the same concern. Keep it simple — Box geometry with ColorRGBA materials.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-002-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-002`
- **Ticket branch**: `ticket/EPIC-002-01`
- **Commit prefix**: `[TICKET-002-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- _To be filled by DEV_

### What didn't work / surprised me

- _To be filled by DEV_

### For future reference

- _To be filled by DEV_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (AppState pattern, registration order, scene setup approach)
