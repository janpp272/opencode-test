# SPRINT-005-02

## Status: `active`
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
- _To be filled during sprint_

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
- _To be filled at sprint end_

### Not Completed
- _To be filled at sprint end_

### Velocity
- **Planned**: 8 points
- **Completed**: _To be filled_

## Retrospective

### What went well
- _To be filled at sprint end_

### What could improve
- _To be filled at sprint end_

### Action items
- _To be filled at sprint end_

## Sprint Learnings

### Estimation accuracy

- _To be filled at sprint end_

### Capacity & planning

- _To be filled at sprint end_

### Collaboration observations

- _To be filled at sprint end_

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| _To be filled_ | _To be filled_ | _To be filled_ |

### Promoted to KNOWLEDGE.md

- _None_

---

**Managed by**: SM
