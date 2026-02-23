# SPRINT-003-02

## Status: `planning`
## Duration: 1 week
## Start Date: 2026-04-12
## End Date: 2026-04-18

## Sprint Goal

Complete the weapon system — WeaponState replaces ShootingState, firing and reload work with ammo management, and a visible 3D handgun model follows the camera CS:GO-style.

## Capacity

| Developer | Available Days | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-007-02 | WeaponState Core (Firing, Reload, Input, ShootingState Deletion) | 5 | DEV | `backlog` | TICKET-006-01 ✅, TICKET-006-02 ✅, TICKET-007-01 ✅ |
| TICKET-007-03 | Weapon Model and Visual Effects (3D Handgun, Recoil, Reload Animation) | 3 | DEV | `backlog` | TICKET-007-02 |

**Total committed**: 8 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-007 | 2 of 3 (TICKET-007-02, TICKET-007-03) | Complete — all 3 tickets done; ready for PO acceptance |

## Notes

- TICKET-007-02 is the critical path ticket — it deletes ShootingState and replaces it with WeaponState. This is a breaking change: the game will not have shooting functionality between ShootingState deletion and WeaponState completion. Both must happen in the same ticket.
- TICKET-007-03 depends on TICKET-007-02 (adds visual model to WeaponState). Recommended order: TICKET-007-02 → TICKET-007-03.
- Dependencies from SPRINT-003-01 (006-01, 006-02, 007-01) are marked with ✅ indicating they must be complete before this sprint starts. If SPRINT-003-01 has carryover, this sprint is at risk.
- Sprint load is 8 points — matches historical velocity exactly.

## Daily Progress

### Day 1 (2026-04-12)
- _Progress notes_

### Day 2 (2026-04-13)
- _Progress notes_

### Day 3 (2026-04-14)
- _Progress notes_

### Day 4 (2026-04-15)
- _Progress notes_

### Day 5 (2026-04-18)
- _Progress notes_

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- _Tickets completed_

### Not Completed
- _Tickets not completed and why_

### Velocity
- **Planned**: 8 points
- **Completed**: _X_ points

## Retrospective

### What went well
- _Item_

### What could improve
- _Item_

### Action items
- _Item (assigned to role)_

## Sprint Learnings

### Estimation accuracy

- _Which estimates were off and why? Any systematic bias?_

### Capacity & planning

- _Was capacity realistic? Were there unplanned interruptions (e.g., S1/S2 CR/bugs)?_

### Collaboration observations

- _How well did roles interact this sprint? Any friction or breakthroughs?_

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| _TICKET-NNN-MM_ | _Summary_ | Yes (KL-XXX) / No |

### Promoted to KNOWLEDGE.md

- _None_

---

**Managed by**: SM
