# SPRINT-002-03

## Status: `planning`
## Duration: 1 week
## Start Date: 2026-03-29
## End Date: 2026-04-04

## Sprint Goal

Complete the playable map — add a building, obstacles, and outdoor lighting to create a fully navigable FPS environment.

## Capacity

| Developer | Available Days | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-005-02 | Building with Enterable Doorway | 3 | DEV | `backlog` | TICKET-005-01 |
| TICKET-005-03 | Obstacles — Walls, Crates, and Ramp | 3 | DEV | `backlog` | TICKET-005-01 |
| TICKET-005-04 | Outdoor Lighting and Visual Differentiation | 2 | DEV | `backlog` | TICKET-005-01 (hard), TICKET-005-02 and TICKET-005-03 (soft) |

**Total committed**: 8 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-005 | 3 of 4 (TICKET-005-02, TICKET-005-03, TICKET-005-04) | Complete — all 4 tickets done; ready for PO acceptance |

## Notes

- TICKET-005-02 (building) and TICKET-005-03 (obstacles) are independent of each other — both depend on TICKET-005-01 from SPRINT-002-02. They can be implemented in either order.
- TICKET-005-04 (lighting) has a soft dependency on 005-02 and 005-03 — it should be done last so all geometry exists for color differentiation. However, it can technically be done earlier since colors can be adjusted when new geometry is added.
- Recommended implementation order: TICKET-005-02 → TICKET-005-03 → TICKET-005-04 (building first provides the most complex collision test, obstacles add variety, lighting polishes everything at the end).

## Daily Progress

### Day 1 (2026-03-29)
- _Sprint begins_

### Day 2 (2026-03-30)
- _Progress notes_

### Day 3 (2026-03-31)
- _Progress notes_

### Day 4 (2026-04-01)
- _Progress notes_

### Day 5 (2026-04-04)
- _Progress notes_

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- _To be filled at sprint end_

### Not Completed
- _To be filled at sprint end_

### Velocity
- **Planned**: 8 points
- **Completed**: _TBD_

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
