# TICKET-005-02: Building with Enterable Doorway

## Epic: EPIC-005
## Stakeholder Request: The player needs to walk around on a map with real obstacles — an outdoor map with buildings, kept small and simple with basic colored textures
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-002-03

## Traceability

- **Stakeholder request**: Outdoor map with buildings, walls, crates, ramps — small and expandable, basic colored textures (from EPIC-005 > Stakeholder Request)
- **Epic**: [EPIC-005](../../epics/EPIC-005.md)
- **Requirements addressed**: REQ-005-03, REQ-005-05, REQ-005-06, REQ-005-07
- **Branch**: `ticket/EPIC-005-02` from `epic/EPIC-005`

## Description

Add a building to the map that the player can enter through a doorway. The building consists of walls, a floor, a roof, and at least one doorway opening. All surfaces have physics collision (`RigidBodyControl(0f)`) so the player collides with the walls, walks on the floor, and cannot pass through the roof. The building is added as a child Node of the MapNode, following the modular architecture established in TICKET-005-01.

SA recommends building dimensions of ~10×8 units with doorways ≥1.2m wide × 2.2m tall relative to the player capsule (0.8m wide × 1.8m tall).

## Acceptance Criteria

- [ ] **AC-01**: A building exists on the map with walls, a floor, a roof, and at least one doorway opening
- [ ] **AC-02**: The player can walk through the doorway into the building interior and back out
- [ ] **AC-03**: The player collides with all building surfaces — cannot walk through walls, floor, or roof (REQ-005-05)
- [ ] **AC-04**: The building is a separate named Node attached as a child of MapNode; removing the building Node does not crash the game (REQ-005-07)
- [ ] **AC-05**: All building materials are programmatically created — no `loadTexture()` or `loadModel()` calls (REQ-005-06)
- [ ] **AC-06**: Building geometry uses `RigidBodyControl(0f)` for all surfaces
- [ ] **AC-07**: Structural tests verify: building Node exists in the scene graph hierarchy
- [ ] **AC-08**: DEV has run the application to verify: player can enter/exit the building, collides with all surfaces (per KL-015)

## Technical Notes

- Building dimensions: ~10×8 units footprint per SA guidance. Walls ~3 units tall. Roof covers the top.
- Doorway must be wide enough for the player capsule (≥1.2 units wide, ≥2.2 units tall per SA guidance).
- Use factory methods (e.g., `createBuilding()`) for readability and modularity.
- The building is constructed from individual Box geometries (walls, floor, roof) — each gets its own `RigidBodyControl(0f)`.
- The doorway is created by omitting geometry in the doorway area (gap in the wall), not by using a special door object.
- Use distinct colors for building materials (e.g., beige/tan walls, darker roof) for visual differentiation (supports REQ-005-10, finalized in TICKET-005-04).

## Dependencies

- TICKET-005-01 (MapState and modular Node structure must exist)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New map element, building geometry with physics collision
- **SA guidance**: Building ~10×8 units, doorways ≥1.2m wide × 2.2m tall. Separate Node for building. Factory methods. RigidBodyControl(0f) on all surfaces. Doorway = gap in wall geometry. See ADR-004 and EPIC-005 SA consultation.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-005-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-005`
- **Ticket branch**: `ticket/EPIC-005-02`
- **Commit prefix**: `[TICKET-005-02]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Factory method pattern (`createBuilding()`, `createBuildingBox()`) kept the building construction clean and consistent — each geometry follows the same create-material-position-attach-physics flow, reducing duplication
- Wall segmentation approach for the doorway (left segment + right segment + lintel above the gap) was straightforward to reason about and produces correct collision — no need for boolean CSG or complex mesh operations
- `depthFirstTraversal` in `removePhysicsControls()` automatically handles cleanup of all building physics bodies with zero additional code — adding 8 new geometries to BuildingNode required no changes to the cleanup path
- Positioning the building via `buildingNode.setLocalTranslation(BUILDING_POSITION)` after constructing all children in local space made the geometry math much simpler — all wall positions are relative to building center

### What didn't work / surprised me

- Half-extent math for jME `Box` requires careful attention: `Box(halfX, halfY, halfZ)` creates a box centered at the geometry's local origin, so positioning walls at building edges means offsetting by `halfWidth - halfThick` rather than `halfWidth` to avoid the wall extending beyond the building footprint
- The doorway side segment width calculation (`halfWidth - halfDoorway`) and centering (`-halfWidth + sideSegHalfWidth`) needed pen-and-paper verification — easy to get off-by-half-thickness errors that leave visible gaps or overlaps between wall segments
- Building needed to be offset significantly from origin (15, 0, -10) to avoid the spawn point at (0, 2, 0); this wasn't in the original ticket estimate but was a quick constant to add

### For future reference

- **Doorway pattern**: Split a wall into left/right side segments + lintel rather than using boolean subtraction. Calculate `sideSegWidth = wallHalfWidth - doorwayHalfWidth`, position each side segment centered on its own half, and add a lintel spanning the doorway width at `DOORWAY_HEIGHT` to `WALL_HEIGHT`. This pattern generalizes to windows (add a sill below as well)
- **Building local-space construction**: Build all children relative to (0,0,0), then translate the parent Node. This avoids recalculating every child position when the building moves
- **Enclosed space sizing**: SA guidance of doorway ≥1.2m wide × 2.2m tall relative to player capsule (0.8×1.8) worked well — the 1.5×2.5 doorway feels natural with enough clearance. Future openings should maintain at least 0.4 units margin beyond player capsule dimensions
- **Physics registration pattern**: Every `createBuildingBox()` call must be followed by `addStaticPhysics()` — forgetting this on any surface means the player passes through it. Consider whether a combined helper would be safer for future tickets with more geometry

### Promoted to KNOWLEDGE.md

- _None yet — doorway segmentation pattern and building local-space construction are candidates if reused in TICKET-005-03 or later_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (building geometry architecture, collision shapes — ADR-004)
