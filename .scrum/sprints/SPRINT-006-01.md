# SPRINT-006-01

## Status: `completed`
## Duration: 1 sprint interval

## Sprint Goal

Build the A* pathfinding system and integrate it into the enemy behavior with PATROL/CHASE states, replacing CirclePatrolControl.

## Capacity

| Developer | Available Intervals | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-013-01 | Grid-based A* Pathfinder (`com.fps.ai`) | 5 | DEV | `done` | None |
| TICKET-013-02 | EnemyBehaviorControl with PATROL/CHASE States | 8 | DEV | `done` | TICKET-013-01 |

**Total committed**: 13 story points

## Execution Log

### Interval 1
- TICKET-013-01 DEV implementation completed (code commit `65fa1d7`, scrum commit `451e0cf`)
- TICKET-013-01 CO review: approved (merge commit `e9e3a23`, review commit `d3e8501`)
- TICKET-013-01 status → `done` (5 pts completed)
- TICKET-013-02 status → `ready` (dependency on 013-01 resolved)

### Interval 2
- TICKET-013-02 DEV implementation completed (code commit `efd7ede`)
- EnemyBehaviorControl created with PATROL/CHASE states, CirclePatrolControl deleted
- EnemyState updated with Grid2D/AStarPathfinder construction, getEnemySpatial(), onDisable()
- PlayerControlState updated with getPlayerNode() accessor
- `./gradlew check` passes, app launches successfully
- TICKET-013-02 status → `review`, awaiting CO review

### Interval 3
- TICKET-013-02 CO review: approved (merge commit `d405a7f`, review commit `38550a8`)
- TICKET-013-02 status → `done` (8 pts completed)
- SPRINT-006-01 all tickets done — sprint complete (13/13 pts)

### Interval 4
- _Progress notes_

### Interval 5
- _Progress notes_

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- TICKET-013-01 (5 pts): Grid-based A* Pathfinder — `com.fps.ai` package with Pathfinder interface, Grid2D, AStarPathfinder, PathUtils. Full unit tests (not just structural — pure computation). CO approved with no must-fix findings.
- TICKET-013-02 (8 pts): EnemyBehaviorControl with PATROL/CHASE states — replaced CirclePatrolControl, updated EnemyState with Grid2D/AStarPathfinder construction, added getEnemySpatial() and onDisable(). CO approved with no must-fix findings.

### Not Completed
- None — all sprint tickets completed.

### Velocity
- **Planned**: 13 points
- **Completed**: 13 points

## Retrospective

### What went well
- TICKET-013-01 pathfinding classes were pure computation, allowing full functional unit tests (not just structural). This is the highest-confidence test coverage in the project.
- Constructor injection pattern (ADR-009) proved its value — EnemyBehaviorControl has zero Application/AppState dependency, making it fully testable.
- Both CO reviews passed with no must-fix findings, indicating high DEV code quality.
- The sequential dependency (013-01 → 013-02) was correctly ordered — 013-02 consumed the pathfinding API exactly as designed.

### What could improve
- Cross-state data access (PlayerControlState.getPlayerNode()) wasn't pre-identified in ticket technical notes. When tickets have inter-state dependencies, the needed accessor methods should be explicitly called out.
- The 8-point TICKET-013-02 was at the upper bound of the estimation scale for a single ticket. While it completed successfully, consider splitting complex behavior + state modifications into separate tickets in future epics.

### Action items
- SM: When creating tickets with cross-state dependencies, list required accessor methods in technical notes (learned from TICKET-013-02)
- DEV: Document rootNode access pattern (`app.getViewPort().getScenes().get(0)`) in learnings for future reference

## Sprint Learnings

### Estimation accuracy

- Both tickets completed within their estimates. 5-point and 8-point estimates were accurate.
- No re-estimation or splits needed.

### Capacity & planning

- Full 13-point capacity utilized (13/13 completed). No unplanned interruptions (no S1/S2 CR/bugs).
- Sequential dependency chain worked well with the DEV→CO→DEV→CO flow.

### Collaboration observations

- DEV→CO handoff was clean in both tickets. CO reviews found no blocking issues.
- The constructor injection pattern made CO review straightforward — dependencies are explicit and verifiable.

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-013-01 | Pure computation classes (Grid2D, AStarPathfinder, PathUtils) allow full functional unit tests, not just structural. Dual constructor pattern separates test and production concerns. Y-axis filtering needed for Grid2D scene-graph construction. | No — project-specific, not broadly applicable |
| TICKET-013-02 | Constructor injection keeps controls decoupled from app-state system. Cross-state accessors (getPlayerNode) should be planned in ticket tech notes. atan2 reset prevents position jumps on CHASE→PATROL. | No — captured in ticket learnings, not broadly applicable |

### Promoted to KNOWLEDGE.md

- _None_

---

**Managed by**: SM
