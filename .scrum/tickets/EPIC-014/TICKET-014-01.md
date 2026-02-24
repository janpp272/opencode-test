# TICKET-014-01: Hitscan Hit Detection & Scene-Graph Raycast

## Epic: EPIC-014
## Stakeholder Request: Add hitscan damage pipeline — when the player fires, a raycast determines what was hit (enemy or world geometry)
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-007-01

## Traceability

- **Stakeholder request**: Add a working weapon system with real hitscan damage, NPC health, tracer visuals, and NPC death animation
- **Epic**: [EPIC-014](../../epics/EPIC-014.md)
- **Requirements addressed**: REQ-014-01, REQ-014-02, REQ-014-16, REQ-014-17, REQ-014-18
- **Branch**: `ticket/EPIC-014-01` from `epic/EPIC-014`

## Description

Add hitscan hit detection to `WeaponState`. When the player fires (left-click while weapon is ready), cast a scene-graph ray from the camera position in the camera's forward direction using `Ray` + `collideWith()` on `rootNode`. Walk up the parent chain of any hit Geometry to find an ancestor Node named `BlockCharacterFactory.CHARACTER_NODE` — if found, the hit is an enemy hit. Extract the hit detection logic into a well-defined private method (e.g., `performHitDetection()`). Handle the case where the ray hits nothing by calculating a max-range point along the camera forward direction. The hit result (hit point, whether enemy was hit, the enemy Node if hit) must be available for subsequent tickets (damage dealing, tracer spawning).

This ticket establishes the foundation of the damage pipeline — subsequent tickets will use its hit detection result to deal damage (TICKET-014-02) and spawn tracers (TICKET-014-03).

## Acceptance Criteria

- [ ] **AC-01**: When the player fires, a `Ray` is cast from `cam.getLocation()` in `cam.getDirection()` and `collideWith()` is called on `rootNode` with `CollisionResults`
- [ ] **AC-02**: Source uses `Ray`, `collideWith()`, `CollisionResults` from jME3. Source does NOT import or call `physicsSpace.rayTest()`
- [ ] **AC-03**: When a ray hit occurs, the code traverses the parent chain (`.getParent()`) of the hit Geometry looking for a Node named `BlockCharacterFactory.CHARACTER_NODE`
- [ ] **AC-04**: When the ray hits world geometry (not an enemy), no damage is dealt and the hit point is recorded
- [ ] **AC-05**: When the ray hits nothing, a max-range point is calculated at `cam.getLocation() + cam.getDirection() * MAX_RANGE`. A `MAX_RANGE` constant exists
- [ ] **AC-06**: Hit detection logic is extracted into a separate private method, keeping the fire flow manageable
- [ ] **AC-07**: Structural tests verify: `Ray` and `CollisionResults` usage, parent-chain traversal to CHARACTER_NODE, MAX_RANGE constant existence, absence of physicsSpace.rayTest()
- [ ] **AC-08**: `./gradlew check` passes and the application launches without errors via `cd game && ./run.sh`

## Technical Notes

- Use scene-graph ray picking (`collideWith()`) — NOT `physicsSpace.rayTest()`. The NPC has no physics body (ADR-009).
- The parent-chain traversal should check `spatial.getName().equals(BlockCharacterFactory.CHARACTER_NODE)` while walking up `.getParent()`.
- Sort `CollisionResults` by `getClosestCollision()` to find the nearest hit.
- The extracted method could return a small result object or set instance fields — DEV decides the implementation approach.
- See KL-005 for structural/reflective test pattern.
- See KL-026 for source-level absence test caveats (avoid naming forbidden classes in Javadoc).

## Dependencies

- None — this is the first ticket in the pipeline.

## SA Consultation Record

- **SA consulted at refinement**: Yes (epic-level consultation covers this ticket)
- **Consultation trigger**: New capability — scene-graph raycast for hit detection
- **SA guidance**: Use scene-graph ray (not physics ray — NPC has no physics body per ADR-009). Parent-chain traversal to CHARACTER_NODE for enemy identification. Direct control lookup preferred over event bus (1 producer, 1 consumer). Method extraction recommended (REQ-014-17).
- **SA consulted during implementation**: No — implementation followed ADR-010 guidance directly (scene-graph ray, parent-chain traversal, method extraction). No new libraries or patterns introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-014-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-014`
- **Ticket branch**: `ticket/EPIC-014-01`
- **Commit prefix**: `[TICKET-014-01]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Storing `rootNode` as an instance field during `initialize()` was cleaner than re-fetching it via `app.getViewPort().getScenes().get(0)` each time — the rootNode reference was already obtained for `weaponModelNode` attachment, just needed to be promoted from local to field scope.
- Setting instance fields (`lastHitPoint`, `lastHitEnemy`) rather than returning a result object from `performHitDetection()` keeps the API simple and avoids creating a new class for this ticket alone. Subsequent tickets can access results via getters.
- KL-026 absence test pattern: checking only non-comment lines (skipping lines starting with `//`, `*`, `/*`) avoids false positives from Javadoc mentioning the forbidden API. This is more robust than avoiding the name entirely in documentation.

### What didn't work / surprised me

- Nothing unexpected — the scene-graph ray API (`Ray` + `collideWith()` + `CollisionResults`) worked exactly as documented in ADR-010. The parent-chain traversal to `CHARACTER_NODE` was straightforward.

### For future reference

- The `findCharacterAncestor()` helper method is reusable — if future tickets need to identify enemy nodes from a spatial reference, this same pattern applies. Consider making it package-private if other weapon-package classes need it.
- The hit result fields (`lastHitPoint`, `lastHitEnemy`) are set per-shot and persist until the next shot. TICKET-014-02 (damage) and TICKET-014-03 (tracer) should read these immediately after `performHitDetection()` sets them, within the same `onAction()` call flow.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (epic-level feasibility — raycast approach, scene-graph traversal)
