# SPRINT-002-02

## Status: `completed`
## Duration: 1 week
## Start Date: 2026-03-22
## End Date: 2026-03-28

## Sprint Goal

Complete EPIC-004 (jump mechanic) and establish the playable map foundation — after this sprint, the player can jump and walks on an enclosed outdoor map with perimeter walls.

## Capacity

| Developer | Available Days | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-004-03 | Jump Mechanic | 2 | DEV | `done` | TICKET-004-02 ✅ |
| TICKET-005-01 | MapState with Ground Plane and Perimeter Walls | 5 | DEV | `done` | TICKET-004-01 ✅, TICKET-004-02 ✅ |

**Total committed**: 7 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-004 | 1 of 3 (TICKET-004-03) | Complete — all 3 tickets done; ready for PO acceptance |
| EPIC-005 | 1 of 4 (TICKET-005-01) | In progress — building, obstacles, and lighting remain (SPRINT-002-03) |

## Notes

- TICKET-004-03 (jump) and TICKET-005-01 (MapState) are independent of each other — both depend on TICKET-004-01 and TICKET-004-02 from SPRINT-002-01, but not on each other. They can be implemented in either order.
- Cross-epic dependency: EPIC-004 tickets are completed in this sprint before EPIC-005 work begins. TICKET-004-03 should be implemented first, then TICKET-005-01.
- TICKET-005-01 replaces WorldState with MapState. This is a significant change that requires updating Main.java registration and deleting the WorldState class.

## Daily Progress

### Day 1 (2026-03-22)
- Sprint activated, both tickets set to `ready`
- TICKET-004-03 (Jump Mechanic) assigned to DEV — implement first to complete EPIC-004
- TICKET-005-01 (MapState) assigned to DEV — blocked until EPIC-004 accepted and integrated
- DEV picking up TICKET-004-03
- DEV completed TICKET-004-03 implementation — MAPPING_JUMP constant, spacebar binding, JUMP_FORCE constant, characterControl.jump() on press, all tests passing
- TICKET-004-03 moved to `review`, requesting CO code review

### Day 2 (2026-03-23)
- CO reviewed TICKET-004-03: APPROVED, merged to `epic/EPIC-004` (commit 37c1de2)
- TICKET-004-03 marked `done` (2 pts completed)
- **EPIC-004 is now complete** — all 3 tickets done (004-01, 004-02, 004-03)
- Notifying PO for EPIC-004 acceptance (Stage 7)
- PO accepts EPIC-004 — physics movement with gravity, collision, and jumping is complete
- Requesting CO to integrate `epic/EPIC-004` to `game/main` and create version tag

### Day 3 (2026-03-24)
- CO integrated `epic/EPIC-004` to `game/main` (merge commit 0b8f03e), tagged `v0.4.0`
- CO created `epic/EPIC-005` from updated `game/main` (includes EPIC-004)
- CO created `ticket/EPIC-005-01` from `epic/EPIC-005`
- DEV picking up TICKET-005-01 (MapState with Ground Plane and Perimeter Walls)

### Day 4 (2026-03-25)
- DEV completed TICKET-005-01 implementation — MapState with 60×60 ground, 4 perimeter walls (8 units tall), Unshaded materials, explicit physics cleanup, WorldState deleted
- All tests passing, app launches successfully
- TICKET-005-01 moved to `review`, requesting CO code review

### Day 5 (2026-03-28)
- CO reviewed TICKET-005-01: APPROVED, merged to `epic/EPIC-005` (commit fef746e)
- TICKET-005-01 marked `done` (5 pts completed)
- All sprint tickets complete — 7/7 points delivered
- Sprint review and retrospective

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- **TICKET-004-03** (2 pts): Jump mechanic — MAPPING_JUMP constant, spacebar binding, JUMP_FORCE named constant, characterControl.jump() on key press, BetterCharacterControl handles ground detection internally
- **TICKET-005-01** (5 pts): MapState replacing WorldState — 60×60 ground plane with gray Unshaded material, 4 perimeter walls (8 units tall) with physics collision, modular scene graph (MapNode → GroundNode + WallsNode), SPAWN_POINT constant, explicit physics cleanup via depthFirstTraversal, WorldState deleted

### Not Completed
- None — all 7 committed points delivered

### Velocity
- **Planned**: 7 points
- **Completed**: 7 points
- **Velocity**: 100%

## Retrospective

### What went well
- Clean execution with zero blockers — both tickets completed within estimates
- Cross-epic sequencing worked smoothly: TICKET-004-03 completed EPIC-004, PO accepted, CO integrated to main, then EPIC-005 branched from updated main
- CO reviews approved on first pass for both tickets — no changes requested
- SPRINT-002-01 retro action item addressed: MapState.cleanup() explicitly removes RigidBodyControl from physics space using depthFirstTraversal
- EPIC-004 successfully completed and integrated (v0.4.0 tagged) — physics movement subsystem is now fully on main

### What could improve
- Source-level tests that check for absence of strings (e.g., `loadTexture`) can match Javadoc comments — should use more precise patterns or regex
- Sprint capacity utilization: 7 of 13 capacity (54%) — sprint could have taken on more work, but the cross-epic dependency (EPIC-004 integration before EPIC-005 start) created a natural bottleneck

### Action items
- [ ] Consider regex-based patterns for source-level absence tests in future tickets (DEV)
- [ ] Evaluate whether future sprints with cross-epic dependencies can be more efficiently loaded (SM)

## Sprint Learnings

### Estimation accuracy

- TICKET-004-03 (2 pts): Accurate — simple, well-scoped addition of a single input mapping and handler. Completed in less than a day.
- TICKET-005-01 (5 pts): Accurate — the scope was significant (new class, deletion of old class, Main.java update, PlayerControlState update, new tests, test updates) but well-defined. Completed in ~1.5 days.
- Both estimates aligned well with actual effort. No re-estimation needed.

### Capacity & planning

- 7 of 13 capacity points committed. The cross-epic dependency (EPIC-004 must integrate before EPIC-005 begins) constrained how much could run in parallel. The gap between TICKET-004-03 completion and TICKET-005-01 start was used for epic integration, which was planned.
- For future sprints with cross-epic work, consider loading additional independent tickets to fill capacity gaps during integration windows.

### Collaboration observations

- DEV → CO handoffs were clean — learnings filled in, tests passing, app verified
- CO reviews approved on first pass — validating DEV's self-testing discipline (KL-015)
- SM → CO coordination for branch management (epic creation, integration, tagging) was smooth — no confusion about branch state
- The EPIC-004 → main integration → EPIC-005 branching pipeline worked as designed

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-004-03 | BetterCharacterControl.setJumpForce() takes Vector3f; Y=300f produces reasonable jump with GRAVITY=30f, MASS=80f | No — specific to current constants, documented in ticket |
| TICKET-004-03 | Jump only needs trigger on key press (isPressed==true); BetterCharacterControl handles impulse timing internally | No — already covered by BetterCharacterControl docs in ticket |
| TICKET-005-01 | `depthFirstTraversal` + `getControl(RigidBodyControl.class)` is the cleanest pattern for removing all physics bodies from a Node hierarchy during cleanup | **Yes** — applies to all future AppStates with physics geometry |
| TICKET-005-01 | Unshaded.j3md with `setColor("Color", ...)` is simpler than Lighting.j3md for placeholder geometry — no UseMaterialColors/Diffuse/Ambient boilerplate | No — KL-012 already covers this implicitly |
| TICKET-005-01 | Source-level absence tests (e.g., `assertFalse(content.contains("loadTexture"))`) can match Javadoc comments — need more precise patterns | No — minor test authoring tip, documented in ticket |

### Promoted to KNOWLEDGE.md

- **KL-019**: Use `depthFirstTraversal` + `getControl(RigidBodyControl.class)` for physics cleanup in AppState.cleanup() (from TICKET-005-01)

---

**Managed by**: SM
