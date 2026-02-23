# SPRINT-004-01

## Status: `planning`
## Duration: 1 sprint interval

## Sprint Goal

Overhaul the player movement system to support three speed modes (walk, sprint, sneak), smooth acceleration/deceleration, and realistic mid-air movement lockout — after this sprint, movement feels natural with weighted starts, snappy stops, and ballistic airborne arcs.

## Capacity

| Developer | Available Intervals | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-009-01 | Base Speed, Sprint/Sneak Input Mappings and Processing | 5 | unassigned | `backlog` | None |
| TICKET-009-02 | Acceleration and Deceleration System | 5 | unassigned | `backlog` | TICKET-009-01 |
| TICKET-009-03 | Mid-Air Movement Lockout and Airborne Velocity Preservation | 5 | unassigned | `backlog` | TICKET-009-01, TICKET-009-02 |

**Total committed**: 15 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-009 | 3 of 3 (TICKET-009-01, TICKET-009-02, TICKET-009-03) | Done — all requirements covered |

## Notes

- Sprint load is 15 points against 13-point capacity. This is a deliberate overcommit (2 points above capacity) to complete EPIC-009 in one sprint. The dependency chain (009-01 → 009-02 → 009-03) is strictly sequential, which reduces integration risk — each ticket builds on the previous one in the same two files. All three tickets modify `PlayerControlState` and `PlayerInputState` within the `com.fps.player` package — no cross-package or cross-epic dependencies.
- Recommended implementation order: TICKET-009-01 → TICKET-009-02 → TICKET-009-03.
- Per KL-003: Sprint/sneak input declarations and their processing are merged into TICKET-009-01 because input mappings without listeners are not independently testable.
- REQ-009-15 (P2 — smooth speed transitions) is included in TICKET-009-02 because it naturally falls out of the acceleration/deceleration model — no additional logic required.
- ADR-007 provides comprehensive architectural guidance for all three tickets.

## Execution Log

### Interval 1
- _Sprint not yet started_

### Interval 2
- _Sprint not yet started_

### Interval 3
- _Sprint not yet started_

### Interval 4
- _Sprint not yet started_

### Interval 5
- _Sprint not yet started_

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | _N/A_ | _N/A_ | _N/A_ |

## Sprint Review

### Completed
- _Sprint not yet completed_

### Not Completed
- _Sprint not yet completed_

### Velocity
- **Planned**: 15 points
- **Completed**: _TBD_

## Retrospective

### What went well
- _Sprint not yet completed_

### What could improve
- _Sprint not yet completed_

### Action items
- _Sprint not yet completed_

## Sprint Learnings

### Estimation accuracy

- _Sprint not yet completed_

### Capacity & planning

- _Sprint not yet completed_

### Collaboration observations

- _Sprint not yet completed_

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| _Sprint not yet completed_ | _N/A_ | _N/A_ |

### Promoted to KNOWLEDGE.md

- _None_

---

**Managed by**: SM
