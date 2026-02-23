# SPRINT-003-01

## Status: `completed`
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
| TICKET-006-01 | Item Data Model (Item, ItemType, Inventory) | 3 | DEV | `done` | None |
| TICKET-007-01 | Weapon Data Model (Weapon, Handgun) | 3 | DEV | `done` | TICKET-006-01 |
| TICKET-006-02 | InventoryState AppState (Hotbar Input, Slot Switching) | 5 | DEV | `done` | TICKET-006-01, TICKET-007-01 |

**Total committed**: 11 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-006 | 2 of 2 (TICKET-006-01, TICKET-006-02) | Done — integrated to `main` (commit `ccec0de`), PO acceptance pending |
| EPIC-007 | 1 of 3 (TICKET-007-01) | In progress — WeaponState and model remain (SPRINT-003-02), `epic/EPIC-007` synced with main |

## Notes

- This sprint contains tickets from two epics (EPIC-006 and EPIC-007) to respect the dependency chain: TICKET-006-01 (Item interface) must exist before TICKET-007-01 (Weapon implements Item), and both must exist before TICKET-006-02 (InventoryState places Handgun in slot 0).
- Recommended implementation order: TICKET-006-01 → TICKET-007-01 → TICKET-006-02.
- All three tickets in TICKET-006-01 and TICKET-007-01 are pure Java (no jME dependencies) — they can have real behavioral unit tests, not just structural/reflective tests. This is a first for the project.
- Sprint load is 11 points against 8-point target velocity. This is above historical average (7.7 pts) but all tickets are well-scoped with clear dependencies, and 2 of 3 are pure Java data model tickets with low integration risk. The 3-point overcommit is deliberate to complete EPIC-006 in one sprint.

## Daily Progress

### Day 1 (2026-04-05)
- Sprint activated, all 3 tickets set to `ready`, assigned to DEV
- EPIC-006 and EPIC-007 set to `in-progress`
- Cross-epic dependency plan: TICKET-006-01 and TICKET-007-01 are pure data models — implement both, merge both to their epic branches, then integrate both epic branches to `main` before starting TICKET-006-02 (which needs code from both packages). TICKET-006-02 will branch from `epic/EPIC-006` after it's synced with `main` containing both data models.
- @CO requested to create `epic/EPIC-006` and `epic/EPIC-007` from `game/main`

### Day 2 (2026-04-06)
- TICKET-006-01 completed: Item interface, ItemType enum, Inventory class — CO reviewed and merged to `epic/EPIC-006` (commit `03ae4d5`)
- TICKET-007-01 completed: Weapon abstract class, Handgun concrete class — CO reviewed and merged to `epic/EPIC-007` (commit `ab15045`)
- Cross-epic sync: CO merged `epic/EPIC-007` into `epic/EPIC-006` so Handgun class is available for TICKET-006-02
- TICKET-006-02 ready to start: both data model dependencies met

### Day 3 (2026-04-07)
- TICKET-006-02 completed: InventoryState AppState — CO reviewed and merged to `epic/EPIC-006` (commit `a75af7d`)
- All EPIC-006 tickets done (2/2). EPIC-006 ready for PO acceptance and integration to `main`
- EPIC-007 has 1/3 tickets done — epic branch stays open for SPRINT-003-02
- CO integrating `epic/EPIC-006` to `main`, updating submodule pointer

### Day 4 (2026-04-08)
- EPIC-006 integrated to `game/main` (merge commit `ccec0de`), all tests pass, app launches
- `epic/EPIC-006` branch deleted
- Submodule pointer updated in outer repo (commit `c44757b`)
- `epic/EPIC-007` synced with main (merge commit `33b39e4`)
- Sprint complete — all 3 tickets done, 11/11 points delivered

### Day 5 (2026-04-11)
- Sprint review and retrospective completed

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| Cross-epic dependency: TICKET-006-02 needs Handgun from EPIC-007 | TICKET-006-02 | SM | `resolved` — CO synced epic branches bidirectionally |

## Sprint Review

### Completed
- TICKET-006-01: Item Data Model (Item, ItemType, Inventory) — 3 pts — merged to `epic/EPIC-006`, integrated to `main`
- TICKET-007-01: Weapon Data Model (Weapon, Handgun) — 3 pts — merged to `epic/EPIC-007`, synced to `main` via EPIC-006 integration
- TICKET-006-02: InventoryState AppState (Hotbar Input, Slot Switching) — 5 pts — merged to `epic/EPIC-006`, integrated to `main`

### Not Completed
- None — all 3 tickets completed

### Velocity
- **Planned**: 11 points
- **Completed**: 11 points

## Retrospective

### What went well
- Cross-epic dependency was handled cleanly via bidirectional epic branch syncs — no code was duplicated, no temporary workarounds
- Pure Java data model tickets (TICKET-006-01, TICKET-007-01) enabled real behavioral unit tests for the first time — higher confidence than structural/reflective tests alone
- All 3 tickets estimated accurately — no re-estimation needed
- Dependency chain (006-01 → 007-01 → 006-02) executed in the planned order with no blockers beyond the anticipated cross-epic sync

### What could improve
- Cross-epic dependencies within the same sprint create branch management overhead (3 sync merges). Future sprints should minimize cross-epic ticket dependencies or integrate shared data models to main early
- Consider integrating completed data model tickets to main mid-sprint (before PO epic acceptance) when other tickets depend on them cross-epic — this would simplify branch management

### Action items
- Document the "bidirectional epic sync" pattern as a known approach for cross-epic dependencies within the same sprint (SM)
- Consider promoting the "pure Java data model enables behavioral tests" pattern to KNOWLEDGE.md if it recurs in SPRINT-003-02 (SM)

## Sprint Learnings

### Estimation accuracy

- All three estimates were accurate: TICKET-006-01 (3 pts) and TICKET-007-01 (3 pts) were clean data model implementations with no surprises. TICKET-006-02 (5 pts) involved jME AppState integration, input mapping registration, and Main.java modification — appropriately scoped at 5 pts.
- No re-estimation was needed. The pure Java scope of the data model tickets reduced estimation risk.

### Capacity & planning

- Capacity was 13 points, committed 11 — sprint completed with all 11 points delivered. No unplanned interruptions (no S1/S2 CR/bugs).
- The 11/13 commitment was appropriate. The dependency chain meant some sequential work was unavoidable, but the overhead was manageable.

### Collaboration observations

- SM→CO→DEV coordination was smooth. CO handled 3 cross-epic sync merges plus 3 ticket-to-epic merges plus 1 epic-to-main integration efficiently.
- The cross-epic sync pattern (merging EPIC-006 into EPIC-007, then EPIC-007 into EPIC-006) worked cleanly but requires careful sequencing. SM must coordinate the order with CO.

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-006-01 | Pure Java data model enables behavioral tests (not just structural/reflective). StubItem pattern for testing interfaces. Source-level "no jME" test using Files.readString(). | No (project-specific, not yet recurring) |
| TICKET-007-01 | Template Method pattern excellent for weapon abstraction. TestWeapon inner class pattern for edge-case ammo testing. Protected constructor enables flexible initial state. Reload math preserves partial mags. | No (weapon-specific, revisit after SPRINT-003-02) |
| TICKET-006-02 | Dual ActionListener+AnalogListener pattern for mixed input. Circular buffer slot wrapping arithmetic. INVENTORY_MAPPINGS bulk array for cleanup. Cross-epic dependency resolved via branch sync. | No (patterns already covered by existing KLs) |

### Promoted to KNOWLEDGE.md

- None this sprint — learnings are ticket-specific. Will revisit for promotion after SPRINT-003-02 when weapon system is complete.

---

**Managed by**: SM
