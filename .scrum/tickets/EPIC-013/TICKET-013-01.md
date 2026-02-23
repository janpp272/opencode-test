# TICKET-013-01: Grid-based A* Pathfinder (`com.fps.ai`)

## Epic: EPIC-013
## Stakeholder Request: Make the NPC hostile and attack the player. Proper pathfinding. NPC should take the most efficient route directly to the player.
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-006-01

## Traceability

- **Stakeholder request**: "Need pathfinding and collision detection for the NPC. The NPC should take the most efficient route directly to the player and 'attack'. Proper pathfinding."
- **Epic**: [EPIC-013](../../epics/EPIC-013.md)
- **Requirements addressed**: REQ-013-01, REQ-013-02, REQ-013-03, REQ-013-04, REQ-013-21, REQ-013-22 (P2), REQ-013-27 (P3)
- **Branch**: `ticket/EPIC-013-01` from `epic/EPIC-013`

## Description

Create a new `com.fps.ai` package containing the pathfinding infrastructure for the game. This is a standalone, testable-in-isolation package that provides grid-based A* pathfinding over the map's XZ plane.

The package contains:
1. **`Pathfinder` interface** — declares `List<Vector3f> findPath(Vector3f start, Vector3f goal)` returning an ordered list of waypoints or an empty list if no path exists.
2. **`Grid2D` class** — a 2D navigation grid where cells are either walkable or blocked. Grid is built at initialization by inspecting the scene graph for obstacle geometry. Cell size is 0.5 world units. The grid operates in the XZ plane (Y is ignored — map is flat). Cells within a buffer distance (~0.4 units, matching NPC effective radius) of blocked cells are also marked blocked to prevent the NPC from clipping through obstacles.
3. **`AStarPathfinder` class** — implements `Pathfinder` using A* search on a `Grid2D`. Returns the shortest obstacle-free path as `List<Vector3f>` waypoints.
4. **Path smoothing (P2)** — remove unnecessary intermediate waypoints for more natural NPC movement (collinear waypoint removal).
5. **`PathUtils` class (P3)** — optional utility class for path post-processing and grid-to-world coordinate conversion.

The pathfinder must correctly navigate through the building doorway (1.5 units wide) in the current map. With 0.5-unit cells and ~0.4-unit NPC radius buffer, the doorway provides 2+ walkable cells of clearance.

Grid construction from scene-graph inspection (REQ-013-21): the `Grid2D` examines actual geometry positions/bounding boxes from the scene graph, not hardcoded obstacle data. This ensures the grid always matches the actual map geometry.

Per ADR-009: `com.fps.ai` is domain-neutral infrastructure — not tied to `com.fps.enemy`. The `Pathfinder` interface enables future algorithm swapping (e.g., NavMesh) without changing consumers.

## Acceptance Criteria

- [ ] **AC-01**: A `Pathfinder` interface exists in `com.fps.ai` with method signature `List<Vector3f> findPath(Vector3f start, Vector3f goal)`.
- [ ] **AC-02**: A `Grid2D` class exists in `com.fps.ai` that represents a 2D navigation grid over the XZ plane with configurable cell size (default 0.5 units). Cells can be queried as walkable or blocked.
- [ ] **AC-03**: `Grid2D` can be constructed from scene-graph data — it does not hardcode obstacle positions. Source does not contain hardcoded obstacle coordinates.
- [ ] **AC-04**: An `AStarPathfinder` class exists in `com.fps.ai` that implements `Pathfinder`, accepts a `Grid2D`, and uses A* search to find paths.
- [ ] **AC-05**: The pathfinder returns valid paths around obstacles — given a grid with known blocked cells, the returned path avoids all blocked cells.
- [ ] **AC-06**: The pathfinder returns valid paths through the 1.5-unit doorway when NPC radius buffer (~0.4 units) is applied — at least 2 walkable cells remain across the doorway.
- [ ] **AC-07**: The pathfinder returns an empty list when no path exists (e.g., start or goal is inside a blocked region).
- [ ] **AC-08**: Grid cells within the NPC radius buffer (~0.4 units) of blocked cells are treated as blocked, preventing the NPC from clipping through obstacles.
- [ ] **AC-09**: (P2) Path smoothing removes unnecessary intermediate waypoints — for a straight-line path, output contains only start and end waypoints.
- [ ] **AC-10**: (P3) A `PathUtils` utility class exists in `com.fps.ai` with static utility methods for path post-processing.
- [ ] **AC-11**: All tests pass with `./gradlew check`. No regressions in existing tests.
- [ ] **AC-12**: Application launches successfully with `./run.sh` (no runtime errors from new classes).

## Technical Notes

- ADR-009 Decision 1 governs this implementation. Grid-based A* was chosen over NavMesh/Recast4j (overkill for current map) and potential fields (can't guarantee doorway pathfinding).
- Grid2D, AStarPathfinder, and PathUtils are pure computation — no jME dependencies beyond `Vector3f`. Fully testable in headless CI (KL-005).
- The grid is built once during initialization, not per-frame. Static map — no dynamic obstacle updates needed.
- Consider using Manhattan or octile distance heuristic (implementation detail for DEV).
- The `Pathfinder` interface is a one-method functional interface — intentionally minimal per ADR-009.

## Dependencies

- None. This ticket is standalone and testable in isolation.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New package (`com.fps.ai`), new architectural pattern (pathfinding infrastructure)
- **SA guidance**: ADR-009 Decision 1 — Grid-based A* in `com.fps.ai`. Pathfinder interface for algorithm swapping. Grid2D built from scene-graph inspection. 0.5-unit cell size. NPC radius buffer for obstacle clearance. Path smoothing as P2 enhancement.
- **SA consulted during implementation**: Not needed — implementation followed ADR-009 guidance exactly, no new libraries or structural changes required

## Definition of Done

This is the **single source of truth** for ticket completion. A ticket is done when:

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-013-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: All code branches are in the `game/` submodule (see [BRANCHING.md](../../BRANCHING.md))
- **Epic branch**: `epic/EPIC-013`
- **Ticket branch**: `ticket/EPIC-013-01`
- **Commit prefix**: `[TICKET-013-01]` (see [BRANCHING.md](../../BRANCHING.md) for conventions)

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Grid2D, AStarPathfinder, and PathUtils are pure computation classes with no jME Application dependency (only Vector3f). This allowed writing full functional unit tests (not just structural/reflective) that run headlessly, giving high confidence in correctness.
- The dual-constructor pattern for Grid2D (manual `(int, int, float)` for testing + scene-graph `(Node, float, float)` for production) cleanly separates concerns and makes pathfinding logic fully testable without a scene graph.
- Chebyshev distance heuristic with 8-connected grid provides natural diagonal movement and is admissible/consistent, so A* finds optimal paths.
- Path smoothing via collinear waypoint removal (cross-product check) is simple and effective — reduces straight-line paths to just start+end waypoints.

### What didn't work / surprised me

- Grid2D scene-graph construction needs Y-axis filtering to avoid treating ground planes and building floors as obstacles. Used two thresholds: skip geometry with top Y < 0.2 (ground/floors) and skip geometry with bottom Y > 2.0 (roofs/high lintels that don't block ground navigation). This ensures the doorway lintel above 2.5m doesn't block pathfinding through the doorway.
- The entity radius buffer expansion uses a square kernel (not circular) for simplicity. For the current map this is conservative but correct — slightly more blocking than necessary at corners, but never under-blocks.

### For future reference

- When adding the scene-graph-based Grid2D construction in the NPC integration ticket, ensure `updateGeometricState()` has been called on the scene Node before passing it to Grid2D constructor, otherwise `getWorldBound()` may return stale or null bounds.
- The A* implementation re-adds nodes to the PriorityQueue when costs improve (lazy deletion pattern). For very large grids, consider using an indexed priority queue for O(log n) decrease-key instead.
- Corner-cutting prevention: diagonal moves require both adjacent orthogonal cells to be walkable. This prevents the NPC from cutting through wall corners.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-009 — pathfinding approach, com.fps.ai package structure)
