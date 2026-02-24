# SPRINT-004-01

## Status: `completed`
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
| TICKET-009-01 | Base Speed, Sprint/Sneak Input Mappings and Processing | 5 | DEV | `done` | None |
| TICKET-009-02 | Acceleration and Deceleration System | 5 | DEV | `done` | TICKET-009-01 |
| TICKET-009-03 | Mid-Air Movement Lockout and Airborne Velocity Preservation | 5 | DEV | `done` | TICKET-009-01, TICKET-009-02 |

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
- Sprint activated. All tickets set to `ready` and assigned to DEV.
- EPIC-009 set to `in-progress`.
- Invoking CO to create `epic/EPIC-009` branch and `ticket/EPIC-009-01` branch.

### Interval 2
- TICKET-009-01 completed. Code commit `42f17f0`, merge commit `3f216e8`. CO review approved (`48b9414`).
- Invoking CO to create `ticket/EPIC-009-02` branch. Invoking DEV to implement TICKET-009-02.

### Interval 3
- TICKET-009-02 completed. Code commit `70a4aee`, merge commit `9c08b8f`. CO review approved (`584ee5f`).
- Invoking CO to create `ticket/EPIC-009-03` branch. Invoking DEV to implement TICKET-009-03.

### Interval 4
- TICKET-009-03 completed. Code commit `bb9bcd4`, merge commit `6b0bf5f`. CO review approved.
- All 3 EPIC-009 tickets are done and merged to `epic/EPIC-009`.
- EPIC-009 set to `review`. Invoking CO to notify PO for Stage 7 acceptance.

### Interval 5
- PO accepted EPIC-009 (commit `9391ee4`).
- CO integrated `epic/EPIC-009` to `main` in `game/` (merge commit `fa36287`). `./gradlew check` passed on `main`. App launches.
- CO deleted `epic/EPIC-009` branch. CO updated submodule pointer (commit `7d31a53`).
- EPIC-009 set to `done`. Sprint completed.

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | _N/A_ | _N/A_ | _N/A_ |

## Sprint Review

### Completed
- TICKET-009-01: Base Speed, Sprint/Sneak Input Mappings and Processing (5 pts) — `done`
- TICKET-009-02: Acceleration and Deceleration System (5 pts) — `done`
- TICKET-009-03: Mid-Air Movement Lockout and Airborne Velocity Preservation (5 pts) — `done`

### Not Completed
- None — all tickets completed.

### Velocity
- **Planned**: 15 points
- **Completed**: 15 points

## Retrospective

### What went well
- ADR-007 provided excellent architectural guidance — all three tickets followed the blueprint with minimal ambiguity.
- Sequential dependency chain (009-01 → 009-02 → 009-03) worked well — each ticket cleanly built on the previous one.
- The 15-point overcommit (vs 13-point capacity) was justified — all tickets completed with no spillover.
- CO merge conflict resolution on TICKET-009-01 was handled cleanly (prior iteration code on epic branch).
- DEV identified the `lastDirection` need for deceleration (not in ADR-007) and handled it correctly.

### What could improve
- The `epic/EPIC-009` branch had pre-existing code from a prior iteration, requiring a `git reset --hard` during TICKET-009-01. Branch hygiene before sprint start would prevent this.
- Existing test count assertions (e.g., `allMappingsContainsAllNineMappings`) are fragile — they break when new mappings are added. Consider a different testing pattern.

### Action items
- (DEV) Consider using a more flexible mapping count assertion pattern in future tests.
- (CO) Verify branch cleanliness before sprint start in future sprints.

## Sprint Learnings

### Estimation accuracy

- All three 5-point tickets completed within expected effort. The estimation was accurate — the sequential dependency chain and single-package scope kept complexity predictable.

### Capacity & planning

- 15 points committed against 13-point capacity (15% overcommit). Completed all 15 points. The overcommit was justified by low integration risk (sequential tickets in same package).

### Collaboration observations

- SM → CO → DEV → CO pipeline worked smoothly. No blockers, no re-estimation needed.
- ADR-007 pre-answered most DEV architectural questions, reducing SA consultation during implementation.
- DEV's `lastDirection` insight for deceleration is a pattern worth noting for future movement work.

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-009-01 | Hardcoded mapping count assertions in tests are fragile. Prior iteration branch state required reset. | No — project-specific test pattern |
| TICKET-009-02 | Floating-point precision causes ±1 frame variance in timing tests. `lastDirection` field needed for deceleration slide. ACCEL_RATE/DECEL_RATE must match base speed for correct timing. | Yes — `lastDirection` pattern for deceleration |
| TICKET-009-03 | `wasOnGround` transition detector is distinct from forbidden `isAirborne` manual state. ADR-007 blueprint made airborne logic straightforward. | No — covered by ADR-007 |

### Promoted to KNOWLEDGE.md

- _Pending promotion at PI-004 completion_

---

**Managed by**: SM
