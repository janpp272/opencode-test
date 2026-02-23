# SPRINT-005-01

## Status: `completed`
## Duration: 1 sprint interval

## Sprint Goal

Build the shared block character model factory and walking animation system — after this sprint, `com.fps.character` provides a reusable Minecraft-style humanoid model with procedural limb animation.

## Capacity

| Developer | Available Intervals | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-011-01 | BlockCharacterFactory — Minecraft-Style Block Character Model | 5 | DEV | `done` | None |
| TICKET-011-02 | WalkAnimationControl — Sinusoidal Limb Animation | 5 | DEV | `done` | TICKET-011-01 |

**Total committed**: 10 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-011 | 2 of 2 (TICKET-011-01, TICKET-011-02) | Done — all P1 and P2 requirements covered |

## Notes

- 10 points committed against 13-point capacity (77% utilization). Remaining 3 points available for S3/S4 CR/bugs.
- TICKET-011-02 depends on TICKET-011-01 — they must be implemented sequentially within this sprint.
- Both epics in PI-005 introduce new packages (`com.fps.character`, `com.fps.enemy`). EPIC-011 must complete before EPIC-012 can start (cross-epic dependency).
- ADR-008 has been created by SA to document the new patterns (AbstractControl, shared model factory, scene-graph movement).
- EPIC-012 tickets are in SPRINT-005-02 — after this sprint completes, the shared model/animation are available for enemy integration.

## Execution Log

### Interval 1
- TICKET-011-01 implemented by DEV — BlockCharacterFactory with pivot Node hierarchy, 30 structural tests
- DEV commit: `54256a6`, all tests pass, app launches
- CO review: approved with zero findings — merged to epic/EPIC-011 (fast-forward)
- CO review commits: `57a68b1`, `39cd651`

### Interval 2
- TICKET-011-02 implemented by DEV — WalkAnimationControl with sinusoidal animation, opposition gait, head bob (P3)
- DEV commit: `b4fadb0`, all tests pass, app launches
- CO review: changes-requested — ClassCastException: head field cast to Node but HEAD is Geometry
- DEV fix commit: `923fdb3` — changed head field from Node to Spatial
- CO re-review: approved — merged to epic/EPIC-011 (fast-forward)
- CO review/status commits: `311ddec`, `d4ee61a`
- All EPIC-011 tickets now done — epic ready for PO acceptance

### Interval 3
- PO accepted EPIC-011 (commit `31c6c67`) — all 12 requirements satisfied (10 P1, 1 P2, 1 P3)
- CO integrated epic/EPIC-011 to game/main (fast-forward to `923fdb3`)
- CO deleted epic/EPIC-011 branch
- CO updated submodule pointer (commit `e55cf5a`)
- SPRINT-005-01 complete — all work done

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
- TICKET-011-01: BlockCharacterFactory (5 pts) — done
- TICKET-011-02: WalkAnimationControl (5 pts) — done (one fix cycle for ClassCastException)
- EPIC-011 accepted by PO, integrated to game/main

### Not Completed
- None — all planned work completed

### Velocity
- **Planned**: 10 points
- **Completed**: 10 points

## Retrospective

### What went well
- Clean ticket breakdown — both tickets were right-sized at 5 points each
- SA's ADR-008 provided clear guidance, no ambiguity during implementation
- Pivot Node pattern worked exactly as designed
- DEV delivered both tickets with comprehensive structural tests (30 tests each)
- P3 head bob feature was implemented as a bonus

### What could improve
- TICKET-011-02 had a ClassCastException bug (head cast to Node instead of Spatial) that CO caught during review. DEV should have caught this during manual testing.
- The bug was noted in learnings but the fix wasn't committed — ensure learnings match committed code.

### Action items
- DEV: Pay closer attention to type safety when mixing Node and Geometry — test runtime behavior before review

## Sprint Learnings

### Estimation accuracy

- Both tickets estimated at 5 points, completed well within that. Estimates were accurate.

### Capacity & planning

- 10 of 13 points committed (77% utilization). No overflow, no idle capacity. Good sprint sizing.

### Collaboration observations

- SA consultation upfront (ADR-008) eliminated architectural questions during implementation
- CO review caught a real runtime bug — the review process works

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-011-01 | jME Box uses half-extents, not full dimensions; spacing gaps needed to hit height target | No — jME-specific detail |
| TICKET-011-02 | Geometry does not extend Node — use Spatial type when holding references that might be either | Yes — general jME type safety rule |

### Promoted to KNOWLEDGE.md

- Spatial vs Node vs Geometry type safety (from TICKET-011-02)

---

**Managed by**: SM
