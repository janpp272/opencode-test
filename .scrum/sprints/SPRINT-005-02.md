# SPRINT-005-02

## Status: `completed`
## Duration: 1 sprint interval

## Sprint Goal

Create the NPC enemy with circular patrol AI — after this sprint, a block character enemy walks in a circle on the map with animated limbs, visible to the player.

## Capacity

| Developer | Available Intervals | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-012-01 | CirclePatrolControl — Circular Patrol Movement | 3 | DEV | `done` | None (within this sprint) |
| TICKET-012-02 | EnemyState AppState — Enemy Lifecycle, Spawning, and Main.java Registration | 5 | DEV | `done` | TICKET-011-01, TICKET-011-02 (done in SPRINT-005-01), TICKET-012-01 |

**Total committed**: 8 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-012 | 2 of 2 (TICKET-012-01, TICKET-012-02) | Done — all P1 and P2 requirements covered |

## Notes

- 8 points committed against 13-point capacity (62% utilization). Remaining 5 points available for S3/S4 CR/bugs.
- TICKET-012-02 depends on TICKET-012-01 AND on TICKET-011-01/TICKET-011-02 from SPRINT-005-01 (must be done first).
- TICKET-012-01 is independent of EPIC-011 — can be started immediately at sprint start.
- After this sprint, PI-005 is complete: enemy visible, walking in circle, animated, no collision with player.
- CO should sync `epic/EPIC-012` from `main` at sprint start if EPIC-011 was integrated to `main` at the end of SPRINT-005-01.

## Execution Log

### Interval 1
- TICKET-012-01 implemented by DEV — CirclePatrolControl with circular patrol, 28 structural tests
- DEV commit: `02bb3cd`, 459 tests pass, app launches
- CO review: approved with zero findings — merged to epic/EPIC-012 (fast-forward)
- CO review/status commits: `74307cb`, `8860ee2`

### Interval 2
- TICKET-012-02 implemented by DEV — EnemyState AppState, Main.java registration, 27 structural tests + MainTest update
- DEV commit: `a1017b3`, 490 tests pass, app launches with enemy spawning at (10,0,10)
- CO review: approved with zero findings — merged to epic/EPIC-012 (fast-forward)
- CO review/status commits: `00218b4`, `bdd91c3`
- All EPIC-012 tickets now done — epic ready for PO acceptance

### Interval 3
- PO accepted EPIC-012 (commit `971fe65`) — all 13 requirements satisfied (12 P1, 1 P2)
- CO integrated epic/EPIC-012 to game/main (fast-forward to `a1017b3`)
- CO created tag v0.5.0 for PI-005 completion
- CO deleted epic/EPIC-012 branch
- CO updated submodule pointer (commit `779f3be`)
- SPRINT-005-02 complete — PI-005 fully delivered

### Interval 4
- _To be filled during sprint_

### Interval 5
- _To be filled during sprint_

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | _N/A_ | _N/A_ | _N/A_ |

## Sprint Review

### Completed
- TICKET-012-01: CirclePatrolControl (3 pts) — done
- TICKET-012-02: EnemyState AppState (5 pts) — done
- EPIC-012 accepted by PO, integrated to game/main, tagged v0.5.0

### Not Completed
- None — all planned work completed

### Velocity
- **Planned**: 8 points
- **Completed**: 8 points

## Retrospective

### What went well
- Both tickets passed CO review on first attempt — zero findings
- Integration ticket (TICKET-012-02) was clean ~20 lines of meaningful logic — well-defined APIs from dependency tickets
- SA's ADR-008 and upfront consultation eliminated all architectural questions
- Total PI-005 delivered: 18 points across 4 tickets, 2 sprints, 2 epics — all accepted

### What could improve
- Source-level absence tests match Javadoc/comments too — need to account for class names in documentation (seen in both TICKET-012-01 and TICKET-012-02)
- Visual verification of enemy behavior was limited to log confirmation in headless CI

### Action items
- DEV: When writing negative source-level tests (asserting a class is NOT used), account for class name mentions in Javadoc/comments

## Sprint Learnings

### Estimation accuracy

- TICKET-012-01 (3 pts) was accurate — straightforward AbstractControl with established pattern
- TICKET-012-02 (5 pts) was accurate — integration ticket with well-defined dependencies

### Capacity & planning

- 8 of 13 points committed (62% utilization). No overflow, no issues. Lower utilization was appropriate given cross-epic dependency.

### Collaboration observations

- Second sprint benefited heavily from SPRINT-005-01 patterns — AbstractControl, structural tests, and factory usage all transferred directly
- CO reviews were clean (both approved first try) — a marked improvement over SPRINT-005-01 where one fix cycle was needed

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-012-01 | Source-level absence tests match Javadoc/comments too | Yes — general testing pitfall |
| TICKET-012-02 | Integration tickets are clean when dependency APIs are well-defined | No — good practice, not a gotcha |

### Promoted to KNOWLEDGE.md

- Source-level absence tests and Javadoc/comments (from TICKET-012-01)

---

**Managed by**: SM
