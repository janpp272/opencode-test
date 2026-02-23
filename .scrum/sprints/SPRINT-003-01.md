# SPRINT-003-01

## Status: `planning`
## Duration: 1 week
## Start Date: 2026-04-05
## End Date: 2026-04-11

## Sprint Goal

Establish the inventory data model and weapon data model — after this sprint, the Item/Inventory/Weapon/Handgun pure Java classes exist and InventoryState manages hotbar input with slot switching.

## Capacity

| Developer | Available Days | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-006-01 | Item Data Model (Item, ItemType, Inventory) | 3 | DEV | `backlog` | None |
| TICKET-007-01 | Weapon Data Model (Weapon, Handgun) | 3 | DEV | `backlog` | TICKET-006-01 |
| TICKET-006-02 | InventoryState AppState (Hotbar Input, Slot Switching) | 5 | DEV | `backlog` | TICKET-006-01, TICKET-007-01 |

**Total committed**: 11 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-006 | 2 of 2 (TICKET-006-01, TICKET-006-02) | Complete — ready for PO acceptance |
| EPIC-007 | 1 of 3 (TICKET-007-01) | In progress — WeaponState and model remain (SPRINT-003-02) |

## Notes

- This sprint contains tickets from two epics (EPIC-006 and EPIC-007) to respect the dependency chain: TICKET-006-01 (Item interface) must exist before TICKET-007-01 (Weapon implements Item), and both must exist before TICKET-006-02 (InventoryState places Handgun in slot 0).
- Recommended implementation order: TICKET-006-01 → TICKET-007-01 → TICKET-006-02.
- All three tickets in TICKET-006-01 and TICKET-007-01 are pure Java (no jME dependencies) — they can have real behavioral unit tests, not just structural/reflective tests. This is a first for the project.
- Sprint load is 11 points against 8-point target velocity. This is above historical average (7.7 pts) but all tickets are well-scoped with clear dependencies, and 2 of 3 are pure Java data model tickets with low integration risk. The 3-point overcommit is deliberate to complete EPIC-006 in one sprint.

## Daily Progress

### Day 1 (2026-04-05)
- _Progress notes_

### Day 2 (2026-04-06)
- _Progress notes_

### Day 3 (2026-04-07)
- _Progress notes_

### Day 4 (2026-04-08)
- _Progress notes_

### Day 5 (2026-04-11)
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
- **Planned**: 11 points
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
