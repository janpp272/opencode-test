# SPRINT-002-03

## Status: `completed`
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
| TICKET-005-02 | Building with Enterable Doorway | 3 | DEV | `done` | TICKET-005-01 ✅ |
| TICKET-005-03 | Obstacles — Walls, Crates, and Ramp | 3 | DEV | `done` | TICKET-005-01 ✅ |
| TICKET-005-04 | Outdoor Lighting and Visual Differentiation | 2 | DEV | `done` | TICKET-005-01 ✅ (hard), TICKET-005-02 ✅ and TICKET-005-03 ✅ (soft) |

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
- Sprint activated, all 3 tickets set to `ready`, assigned to DEV
- Recommended order: TICKET-005-02 → TICKET-005-03 → TICKET-005-04
- CO created `ticket/EPIC-005-02` from `epic/EPIC-005`
- DEV picked up TICKET-005-02 (Building with Enterable Doorway)
- DEV completed TICKET-005-02 implementation — BuildingNode with 8 geometry pieces (floor, roof, 3 solid walls, 2 doorway segments, lintel), 10×8 footprint, 1.5×2.5 doorway, all with RigidBodyControl(0f), Unshaded materials, 14 new structural tests
- TICKET-005-02 moved to `review`, requesting CO code review

### Day 2 (2026-03-30)
- CO reviewed TICKET-005-02: APPROVED (after learnings filled), merged to `epic/EPIC-005` (commit 1527141)
- TICKET-005-02 marked `done` (3 pts completed)
- Requesting CO to create `ticket/EPIC-005-03` from `epic/EPIC-005`
- DEV to pick up TICKET-005-03 (Obstacles — Walls, Crates, and Ramp)

### Day 3 (2026-03-31)
- CO reviewed TICKET-005-03: APPROVED, merged to `epic/EPIC-005` (commit 81ee936)
- TICKET-005-03 marked `done` (3 pts completed — 6/8 sprint points done)
- CO noted MapState is 608 lines — SA should evaluate extraction at epic integration gate
- Requesting CO to create `ticket/EPIC-005-04` from `epic/EPIC-005`
- DEV to pick up TICKET-005-04 (Outdoor Lighting and Visual Differentiation) — final ticket

### Day 4 (2026-04-01)
- CO created `ticket/EPIC-005-03` from `epic/EPIC-005`
- DEV completed TICKET-005-03 implementation — ObstaclesNode with freestanding wall, 2 crates (1×1×1 and 1.5³), ramp at 30°, all with RigidBodyControl(0f), 13 new tests
- TICKET-005-03 moved to `review`
- CO created `ticket/EPIC-005-04` from `epic/EPIC-005`
- DEV completed TICKET-005-04 implementation — switched all materials from Unshaded.j3md to Lighting.j3md via createLightingMaterial() factory, tuned sunlight/ambient colors, 8 distinct element colors, 17 new tests
- TICKET-005-04 moved to `review`
- CO reviewed TICKET-005-04: APPROVED, merged to `epic/EPIC-005` (commit 6c15427)
- TICKET-005-04 marked `done` (2 pts completed — 8/8 sprint points done)
- **All sprint tickets complete — EPIC-005 is fully implemented on `epic/EPIC-005`**
- EPIC-005 ready for PO acceptance

### Day 5 (2026-04-04)
- Sprint review and retrospective completed
- KL-020 promoted to KNOWLEDGE.md (Lighting.j3md parameters)
- Sprint marked `completed` — 8/8 points delivered
- **EPIC-005 is fully implemented on `epic/EPIC-005`** — all 4 tickets done
- Requesting PO acceptance of EPIC-005
- After PO acceptance: CO to integrate `epic/EPIC-005` to `game/main` and tag v0.5.0

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- **TICKET-005-02** (3 pts): Building with enterable doorway — 10×8 footprint, 8 geometry pieces (floor, roof, 3 solid walls, 2 doorway segments, lintel), 1.5×2.5 doorway, all with RigidBodyControl(0f), BuildingNode as child of MapNode
- **TICKET-005-03** (3 pts): Obstacles — freestanding wall (4×2×0.3), two crates (1×1×1 and 1.5³), ramp at 30° angle, all with RigidBodyControl(0f), ObstaclesNode as child of MapNode
- **TICKET-005-04** (2 pts): Outdoor lighting — switched from Unshaded.j3md to Lighting.j3md for depth perception, DirectionalLight (warm white sunlight), AmbientLight (cool fill), 8 distinct element colors via createLightingMaterial() factory

### Not Completed
- None — all 8 committed points delivered

### Velocity
- **Planned**: 8 points
- **Completed**: 8 points
- **Velocity**: 100%

## Retrospective

### What went well
- Clean execution with zero blockers — all 3 tickets completed within estimates
- Factory method patterns established in TICKET-005-02 (createBuildingBox) translated directly to TICKET-005-03 (createObstacleBox) and TICKET-005-04 (createLightingMaterial) — consistent patterns accelerated later tickets
- CO reviews approved on first pass for TICKET-005-03 and TICKET-005-04 (TICKET-005-02 needed learnings filled — one-time process reminder)
- KL-019 (depthFirstTraversal cleanup) continued to pay off — adding 12 new physics bodies across 2 tickets required zero changes to cleanup code
- Recommended ticket order (building → obstacles → lighting) proved correct — lighting ticket was simplified because all geometry already existed

### What could improve
- TICKET-005-02 was initially blocked on learnings section — DEV should fill learnings before marking `review` (process reminder issued, subsequent tickets complied)
- MapState.java grew to 600+ lines across this sprint — SA should evaluate whether extraction is needed at the epic integration gate
- CO noted a stale Javadoc reference ("Unshaded material" in createWall()) after the Lighting.j3md switch — minor but indicates Javadoc wasn't fully updated during the material paradigm change

### Action items
- [ ] SA to evaluate MapState.java size at EPIC-005 integration gate — consider extracting building/obstacle creation into helper classes (SA)
- [ ] DEV to always fill learnings before marking tickets as `review` (DEV — process compliance)
- [ ] Consider promoting Lighting.j3md material pattern to KNOWLEDGE.md if it becomes the standard (SM — at next retro)

## Sprint Learnings

### Estimation accuracy

- TICKET-005-02 (3 pts): Accurate — building geometry with 8 surfaces and doorway segmentation was moderately complex, completed in ~1 day
- TICKET-005-03 (3 pts): Accurate — obstacle variety (wall, crates, ramp with rotation) was comparable in complexity to the building, completed in ~1 day
- TICKET-005-04 (2 pts): Accurate — material switch and color tuning was a focused polish pass, completed in less than a day
- All estimates aligned well with actual effort. No re-estimation needed.

### Capacity & planning

- 8 of 13 capacity points committed (62%). All tickets were within EPIC-005 with sequential dependencies (005-04 soft-depends on 005-02 and 005-03), limiting parallelism.
- Sprint completed efficiently — no idle time between tickets thanks to immediate CO branch creation and reviews.
- Future sprints could load cross-epic tickets to fill remaining capacity when single-epic sprints don't reach capacity.

### Collaboration observations

- DEV → CO handoffs were clean after the initial learnings reminder on TICKET-005-02
- CO reviews consistently thorough — caught stale Javadoc as a non-blocking observation
- CO proactively flagged MapState.java file size as a future concern — good architectural awareness
- Factory method patterns established early in the sprint cascaded benefits through subsequent tickets

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-005-02 | Doorway segmentation pattern (left/right segments + lintel) for creating openings in walls | No — specific to building construction, documented in ticket |
| TICKET-005-02 | Build children in local space, translate parent Node for positioning | No — standard jME pattern, documented in ticket |
| TICKET-005-02 | Half-extent math requires careful attention — offset by `halfWidth - halfThick` for edge positioning | No — jME Box geometry detail, documented in ticket |
| TICKET-005-03 | RigidBodyControl(0f) correctly inherits geometry rotation — no special config for rotated physics shapes | No — jME behavior, documented in ticket |
| TICKET-005-03 | Ramp Y positioning needs sin(angle) × halfLength to rest on ground plane | No — trigonometry detail, documented in ticket |
| TICKET-005-04 | Lighting.j3md requires three parameters: UseMaterialColors=true, Diffuse, and Ambient — omitting any causes visual issues | **Yes** — critical for any future material work |
| TICKET-005-04 | Unshaded.j3md completely ignores all lights — Lighting.j3md is required for depth-distinguishable 3D rendering | **Yes** — clarifies when to use each material definition |

### Promoted to KNOWLEDGE.md

- **KL-020**: Lighting.j3md requires `UseMaterialColors=true`, `Diffuse`, and `Ambient` parameters — omitting any causes unexpected visual behavior. Use Lighting.j3md (not Unshaded.j3md) when depth-distinguishable 3D rendering is needed. (from TICKET-005-04)

---

**Managed by**: SM
