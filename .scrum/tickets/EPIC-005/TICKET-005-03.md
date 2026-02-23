# TICKET-005-03: Obstacles — Walls, Crates, and Ramp

## Epic: EPIC-005
## Stakeholder Request: The player needs to walk around on a map with real obstacles — an outdoor map with buildings, kept small and simple with basic colored textures
## Status: `ready`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-002-03

## Traceability

- **Stakeholder request**: Outdoor map with buildings, walls, crates, ramps — small and expandable, basic colored textures (from EPIC-005 > Stakeholder Request)
- **Epic**: [EPIC-005](../../epics/EPIC-005.md)
- **Requirements addressed**: REQ-005-04, REQ-005-05, REQ-005-06, REQ-005-07
- **Branch**: `ticket/EPIC-005-03` from `epic/EPIC-005`

## Description

Add obstacle variety to the map: at least one freestanding wall (partial cover), at least two crates/boxes of varying size, and at least one ramp or staircase that the player can walk up to reach a higher elevation. All obstacles have physics collision and are organized as a child Node of MapNode, following the modular architecture.

These obstacles create navigation challenges, cover positions, and elevation changes — the building blocks of FPS level design per the epic's business value description.

## Acceptance Criteria

- [ ] **AC-01**: At least one freestanding wall exists on the map (partial cover — not connected to perimeter or building)
- [ ] **AC-02**: At least two crates/boxes of varying size exist on the map
- [ ] **AC-03**: At least one ramp or staircase exists that the player can walk up to reach a higher elevation (REQ-005-04)
- [ ] **AC-04**: The player collides with all obstacles — cannot walk through walls, crates, or ramps (REQ-005-05)
- [ ] **AC-05**: All obstacles use `RigidBodyControl(0f)` for physics collision
- [ ] **AC-06**: Obstacles are organized as a separate named Node (or Nodes) attached as children of MapNode; removing the obstacle Node does not crash the game (REQ-005-07)
- [ ] **AC-07**: All obstacle materials are programmatically created — no `loadTexture()` or `loadModel()` calls (REQ-005-06)
- [ ] **AC-08**: Structural tests verify: obstacle Node(s) exist in the scene graph hierarchy
- [ ] **AC-09**: DEV has run the application to verify: player collides with all obstacles, can walk up the ramp to reach a higher elevation (per KL-015)

## Technical Notes

- Freestanding wall: a Box geometry ~4 units wide × 2 units tall × 0.3 units thick, positioned somewhere on the map as partial cover.
- Crates: Box geometries of varying sizes (e.g., 1×1×1 and 1.5×1.5×1.5). Position them near the building or walls for tactical cover.
- Ramp: a Box geometry rotated to create an incline, or a wedge shape. The player should be able to walk up it to gain elevation. `BetterCharacterControl` handles slope walking up to a certain angle — keep the ramp angle ≤45° for reliable walking.
- Use factory methods (e.g., `createCrate(size, position)`, `createRamp()`, `createWall(dimensions, position)`) for modularity.
- Use distinct colors: brown for crates, grey for walls, etc. (supports REQ-005-10, finalized in TICKET-005-04).

## Dependencies

- TICKET-005-01 (MapState and modular Node structure must exist)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New map elements, obstacle geometry with physics collision
- **SA guidance**: Factory methods for each obstacle type. RigidBodyControl(0f) on all. Separate obstacle Node in scene graph. Ramp angle ≤45° for BetterCharacterControl compatibility. See ADR-004 and EPIC-005 SA consultation.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-005-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-005`
- **Ticket branch**: `ticket/EPIC-005-03`
- **Commit prefix**: `[TICKET-005-03]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The `createBuildingBox()` helper pattern from TICKET-005-02 translated directly into `createObstacleBox()` — reusing the same factory-method approach made adding new obstacle types trivial (create box, set material, set position, attach, add physics).
- Building in world coordinates and attaching directly to ObstaclesNode (rather than translating the parent Node) kept the math simple for obstacles scattered across the map.
- Using a 30° ramp angle (well under the 45° BetterCharacterControl limit) gave comfortable margin for reliable slope walking.

### What didn't work / surprised me

- Ramp positioning requires careful trigonometry: the center Y position must account for `sin(angle) * halfLength` so the low end rests on the ground plane. Easy to get wrong if you don't draw it out.
- The `Quaternion.fromAngleAxis()` API requires the angle in radians and a unit vector — `Math.toRadians()` is essential to avoid using degrees directly.

### For future reference

- For rotated physics bodies (like the ramp), `RigidBodyControl(0f)` correctly inherits the geometry's rotation — no special physics shape configuration needed.
- When adding new obstacle types in the future, follow the pattern: create factory method → attach to ObstaclesNode → call `addStaticPhysics()`. The `depthFirstTraversal` cleanup handles any number of physics bodies automatically (KL-019).
- Distinct color constants per obstacle type (CRATE_COLOR, OBSTACLE_WALL_COLOR, RAMP_COLOR) will make the visual-differentiation ticket (TICKET-005-04) straightforward.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (obstacle geometry, ramp physics, modular scene graph — ADR-004)
