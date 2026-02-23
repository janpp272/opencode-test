# SPRINT-002-01

## Status: `completed`
## Duration: 1 week
## Start Date: 2026-03-15
## End Date: 2026-03-21

## Sprint Goal

Integrate Bullet physics engine and implement physics-based player movement — after this sprint, the player walks on solid ground with gravity, collision, and camera-following-node mechanics.

## Capacity

| Developer | Available Days | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-004-01 | Bullet Physics Dependencies and BulletAppState Registration | 3 | DEV | `done` | None |
| TICKET-004-02 | Physics-Based Player Movement with BetterCharacterControl | 5 | DEV | `done` | TICKET-004-01 ✅ |

**Total committed**: 8 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-004 | 2 of 3 (TICKET-004-01, TICKET-004-02) | In progress — jump mechanic remains (SPRINT-002-02) |

## Daily Progress

### Day 1 (2026-03-15)
- Sprint activated, tickets set to `ready`
- Requesting CO to create epic branch `epic/EPIC-004`
- CO created `epic/EPIC-004` from `game/main` @ 834dc3e
- DEV picking up TICKET-004-01
- DEV completed TICKET-004-01 implementation. Note: used `jme3-jbullet` instead of `jme3-bullet`+`jme3-bullet-native` (artifacts don't exist for jME 3.6.1)
- TICKET-004-01 moved to `review`, requesting CO code review

### Day 2 (2026-03-16)
- CO reviewed TICKET-004-01: APPROVED, merged to `epic/EPIC-004` (commit 820a33b)
- TICKET-004-01 marked `done` (3 pts completed)
- TICKET-004-01 dependency resolved — TICKET-004-02 unblocked
- DEV picking up TICKET-004-02

### Day 3 (2026-03-17)
- DEV completed TICKET-004-02 implementation (84 tests passing, application launched successfully)
- TICKET-004-02 moved to `review`, requesting CO code review
- Key changes: PlayerControlState refactored to BetterCharacterControl, WorldState ground+pillars have RigidBodyControl(0f), MOVE_SPEED migrated, ShootingState unchanged

### Day 4 (2026-03-18)
- CO reviewed TICKET-004-02: APPROVED, merged to `epic/EPIC-004` (commit c574d5d)
- TICKET-004-02 marked `done` (5 pts completed)
- All sprint tickets complete — 8/8 points delivered
- Sprint completed ahead of schedule (Day 4 of 5)

### Day 5 (2026-03-21)
- Sprint review and retrospective

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- **TICKET-004-01** (3 pts): Bullet physics dependencies added (`jme3-jbullet`), BulletAppState registered as first AppState, PHYSICS_DEBUG constant for debug visualization toggle
- **TICKET-004-02** (5 pts): PlayerControlState refactored to BetterCharacterControl-driven physics movement, camera follows player node, WASD movement relative to camera facing, gravity and ground collision working, WorldState ground+pillars have RigidBodyControl(0f), MOVE_SPEED migrated, ShootingState unchanged

### Not Completed
- None — all 8 committed points delivered

### Velocity
- **Planned**: 8 points
- **Completed**: 8 points
- **Velocity**: 100%

## Retrospective

### What went well
- Clean execution with zero blockers — dependency chain (004-01 → 004-02) worked smoothly
- DEV discovered `jme3-jbullet` artifact discrepancy early and resolved it without blocking
- Both tickets completed within estimates (3 pts and 5 pts respectively)
- CO review process smooth — both reviews approved on first pass, no changes requested
- KL-015 process compliance: DEV ran application for both tickets, CO ran tests before reviewing
- ShootingState zero-change requirement (AC-06) validated KL-010 AppState decoupling pattern
- Sprint completed on Day 4 of 5 — ahead of schedule

### What could improve
- WorldState.cleanup() doesn't explicitly remove RigidBodyControl from physics space (CO noted as informational — to address in EPIC-005 MapState work)
- ADR-004 references `jme3-bullet`+`jme3-bullet-native` which don't exist for jME 3.6.1 — should be updated to reflect `jme3-jbullet`

### Action items
- [x] Promote `jme3-jbullet` discovery to KNOWLEDGE.md (KL-016) ✅
- [ ] Update ADR-004 to reference `jme3-jbullet` instead of `jme3-bullet`+`jme3-bullet-native` (SA action)
- [ ] Ensure MapState (EPIC-005) includes explicit physics cleanup in cleanup() method

## Sprint Learnings

### Estimation accuracy

- Both tickets landed within estimates: TICKET-004-01 (3 pts) and TICKET-004-02 (5 pts) required no re-estimation
- Sequencing was correct — physics infrastructure (004-01) before physics movement (004-02) prevented any blocking issues

### Capacity & planning

- 8 of 13 capacity points committed; completed all 8 by Day 4 — suggests room for slightly more ambitious sprint loading, but conservative approach was appropriate for first PI-002 sprint with new physics subsystem

### Collaboration observations

- DEV → CO handoffs were clean — learnings filled in, tests passing, application verified
- CO reviews approved on first pass — no changes requested, validating DEV's thorough self-testing
- SM orchestration overhead was minimal due to clear ticket dependencies and no blockers
- The jme3-jbullet discovery was handled well by DEV (documented, not escalated unnecessarily since it was a dependency name issue, not architectural)

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-004-01 | `jme3-bullet`/`jme3-bullet-native` don't exist for jME 3.6.1; use `jme3-jbullet` (identical API) | **Yes** — affects all future Bullet physics tickets |
| TICKET-004-01 | PHYSICS_DEBUG constant pattern for debug toggle | No — project-specific, documented in ticket |
| TICKET-004-02 | `BetterCharacterControl.warp()` needed alongside `setLocalTranslation()` for spawn positioning | **Yes** — will apply to TICKET-004-03 (jump) and any future spawn/teleport work |
| TICKET-004-02 | `RigidBodyControl(0f)` is truly zero-config for static collision | No — already documented in ADR-004 |
| TICKET-004-02 | `setWalkDirection()` needs `tpf` scaling for frame-rate independence | **Yes** — subtle, will apply to any future movement code |

### Promoted to KNOWLEDGE.md

- **KL-016**: jME 3.4+ uses `jme3-jbullet`, not `jme3-bullet` + `jme3-bullet-native` (from TICKET-004-01)
- **KL-017**: BetterCharacterControl.warp() required alongside setLocalTranslation() for spawn positioning (from TICKET-004-02)
- **KL-018**: BetterCharacterControl.setWalkDirection() needs tpf scaling (from TICKET-004-02)

---

**Managed by**: SM
