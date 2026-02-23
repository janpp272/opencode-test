# Code Review: TICKET-013-01 — Grid-based A* Pathfinder

## Review Type: `epic-ticket`
## Reference: TICKET-013-01
## Epic: EPIC-013
## Title: Grid-based A* Pathfinder (`com.fps.ai`)
## Status: `approved`
## Reviewed by: CO
## Date: 2026-02-23

## Branch Under Review

- **Branch**: `ticket/EPIC-013-01`
- **Target**: `epic/EPIC-013`

## Learnings Verification

- [x] **Learnings section filled in**: DEV has recorded detailed learnings covering pure-computation testability, dual-constructor pattern for Grid2D, Chebyshev heuristic for 8-connected grids, Y-axis filtering for scene-graph construction, square-kernel radius buffer, lazy-deletion priority queue pattern, and corner-cutting prevention

## Review Checklist

### Code Cleanliness
- [x] Code is consistently formatted
- [x] Naming conventions are followed (variables, functions, files, modules)
- [x] No commented-out code left behind
- [x] No debug/console output left in production code
- [x] Functions and modules have clear, single responsibilities

### Completeness
- [x] No missing files or imports
- [x] No dead code or unused dependencies
- [x] All new files are properly referenced/exported
- [x] Configuration files are updated where needed

### Test Coverage
- [x] Tests exist for new functionality
- [x] Test files follow project test conventions
- [x] No test files are missing or empty stubs

### Code Organization
- [x] File/folder structure follows project conventions
- [x] No files in wrong directories
- [x] Module boundaries are respected

### Project Health
- [x] `.gitignore` is up to date
- [x] No secrets, credentials, or sensitive data committed
- [x] No unnecessarily large files committed

## Findings

### Must Fix (blocks integration)

_None._

### Should Fix (recommended)

| # | File | Line(s) | Issue | Assigned To |
|---|------|---------|-------|------------|
| 1 | `AStarPathfinderTest.java` | 291-318 | PathUtils tests are structural-only (reflection-based). Since PathUtils is pure computation with no jME dependency, functional unit tests for `pathLength()`, `waypointCount()`, `isValidPath()`, and `direction()` would strengthen coverage. Consider adding in a follow-up. | DEV |

### Notes (informational)

- No `loadTexture()`, `loadModel()`, or `loadAsset()` calls — KL-012 satisfied trivially (pure computation classes with no asset dependencies).
- No `Application`, `BaseAppState`, or `AppState` imports — all four classes depend only on `com.jme3.math.Vector3f` and jME scene-graph types (`Node`, `Geometry`, `BoundingBox`, `BoundingVolume`, `Spatial`). Fully testable in headless CI (KL-005).
- KL-026 check: source-level absence tests in `Grid2DTest.sourceDoesNotHardcodeObstaclePositions()` assert against specific coordinate literals (`new Vector3f(-5f, 1f, 5f)`, etc.). These literals do not appear in Grid2D.java Javadoc or comments — no false-positive risk.
- ADR-009 Decision 1 compliance verified: `Pathfinder` is a `@FunctionalInterface` with `List<Vector3f> findPath(Vector3f, Vector3f)`; `Grid2D` has configurable cell size (default 0.5), scene-graph constructor, and entity radius buffer; `AStarPathfinder` implements `Pathfinder` using A* on `Grid2D` with 8-connected grid and Chebyshev heuristic; `PathUtils` provides static path utility methods. All classes in `com.fps.ai` package as specified.
- Test coverage is strong: 3 test files (PathfinderTest, Grid2DTest, AStarPathfinderTest) with a good mix of structural and functional tests. The functional tests exercise actual A* pathfinding — empty grids, obstacle avoidance, narrow doorways, blocked start/goal, start-equals-goal, collinear waypoint smoothing, and walkability verification of all returned waypoints.
- The `smoothPath()` method in AStarPathfinder is package-private (no access modifier), allowing direct testing from the same package if needed. This is an appropriate visibility choice.
- Grid2D's Y-axis filtering (skip geometry with topY < 0.2 for ground, skip geometry with bottomY > 2.0 for roofs) is a pragmatic solution well-documented in both code comments and the Learnings section.
- Corner-cutting prevention for diagonal moves (lines 129-133 of AStarPathfinder) is correctly implemented — both adjacent orthogonal cells must be walkable before allowing a diagonal move.
- The entity radius buffer expansion (Grid2D lines 191-220) correctly copies the blocked state before expansion to prevent cascading — expanding from the original blocked cells, not from already-expanded cells.
- Commit `65fa1d7` uses the correct `[TICKET-013-01]` prefix per branching conventions.
- PathUtils structural tests are located in `AStarPathfinderTest.java` rather than a separate `PathUtilsTest.java`. This is a minor organizational deviation but acceptable given the tests are clearly sectioned and the AC-10 tests are self-contained.

## Acceptance Criteria Verification

- [x] **AC-01**: `Pathfinder` interface in `com.fps.ai` with `List<Vector3f> findPath(Vector3f start, Vector3f goal)` — verified in source and `PathfinderTest`
- [x] **AC-02**: `Grid2D` with configurable cell size (default 0.5) — `DEFAULT_CELL_SIZE = 0.5f`, constructor accepts cell size parameter
- [x] **AC-03**: Grid2D from scene-graph data, no hardcoded obstacle coordinates — uses `depthFirstTraversal` + `getWorldBound()` + `BoundingBox`; absence tests verify no hardcoded coordinates
- [x] **AC-04**: `AStarPathfinder implements Pathfinder`, accepts `Grid2D`, uses A* — verified structurally and functionally
- [x] **AC-05**: Returns valid paths around obstacles — `findsPathAroundObstacle()` and `allWaypointsAreWalkable()` tests verify
- [x] **AC-06**: Path through 1.5-unit doorway with NPC radius buffer — `findsPathThroughNarrowDoorway()` test with 3-cell doorway at 0.5 cell size
- [x] **AC-07**: Returns empty list when no path exists — three tests: unreachable goal, blocked start, blocked goal
- [x] **AC-08**: NPC radius buffer marks nearby cells as blocked — `applyEntityRadiusBuffer()` implementation with `DEFAULT_ENTITY_RADIUS = 0.4f`
- [x] **AC-09**: (P2) Path smoothing removes collinear waypoints — `smoothPathRemovesCollinearPoints()` verifies straight-line → 2 waypoints; `smoothPathKeepsTurnPoints()` verifies turn points preserved
- [x] **AC-10**: (P3) PathUtils utility class exists — verified as `final` with static methods in `com.fps.ai`
- [x] **AC-11**: All tests pass — `./gradlew check` BUILD SUCCESSFUL
- [x] **AC-12**: App launches — status `review` indicates DEV verified launch

## Integration Decision

- [x] **Approved**: Ready to merge (ticket→epic)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

**Note**: The one should-fix (functional tests for PathUtils) is a recommendation for a follow-up, not a blocker. PathUtils is a P3 utility class with trivially simple methods, and its structural coverage is present.

## Integration Record

- **Merged to**: `epic/EPIC-013`
- **Merge date**: 2026-02-23
- **Merge commit**: e9e3a23
- **Branch deleted**: Yes

## Learnings

### Recurring issues observed

- None — this is the first ticket of EPIC-013 and establishes clean patterns for the `com.fps.ai` package.

### Conventions to reinforce or establish

- The pure-computation pattern (no jME Application dependency, only `Vector3f` and scene-graph types) demonstrated by Grid2D, AStarPathfinder, and PathUtils is an excellent model for testability. Future AI/pathfinding classes should follow this pattern — keeping Application out of computation classes enables full functional unit tests in headless CI.
- The dual-constructor pattern (manual for testing, scene-graph for production) in Grid2D is a clean approach for classes that need runtime scene data but also need to be independently testable. This should be the reference pattern for future classes that build data from the scene graph.

### Structural observations

- The `com.fps.ai` package is established with 4 source files and 3 test files. The package is correctly domain-neutral — no imports from `com.fps.enemy`, `com.fps.player`, or any other game-domain package. Only jME core types are used. This validates ADR-009's decision to place pathfinding in its own package.
- The 7-file implementation (4 source + 3 test) for a 5-point ticket is appropriately sized. Code is well-documented with Javadoc, REQ traceability, and ADR references throughout.

### Promoted to KNOWLEDGE.md

- None

---

**Reviewed by**: CO
**SA consulted**: No (implementation follows ADR-009 Decision 1 exactly; no new libraries, structural deviations, or architectural concerns)
