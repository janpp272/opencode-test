# SPRINT-008-02

## Status: `completed`
## Duration: 1 sprint interval

## Sprint Goal

Complete game reset mechanism, settings menu with sensitivity/volume controls, and death screen buttons — full game loop with restart and settings.

## Capacity

| Developer | Available Intervals | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-015-05 | Game Reset — Detach/Reattach Gameplay AppStates | 5 | DEV | `done` | TICKET-015-01, TICKET-015-03 |
| TICKET-015-06 | SettingsMenuState — Mouse Sensitivity & Master Volume | 3 | DEV | `done` | TICKET-015-01, TICKET-015-02, TICKET-015-05 |
| TICKET-015-07 | Death Screen Buttons — Restart, Return to Menu, Quit | 2 | DEV | `done` | TICKET-015-01, TICKET-015-02, TICKET-015-05 |

**Total committed**: 10 story points

## Execution Log

### Interval 1
- TICKET-015-05 DEV implementation completed, submitted for CO review
- GameManager rewritten: tracked instances, attach/detach extraction, BulletAppState persistence
- PlayerHealthState modified: triggerDeath() now calls GameManager.requestState(DEAD)
- 15 new GameManagerTest tests + 4 new PlayerHealthStateTest tests

### Interval 2
- TICKET-015-05 CO review approved (0 findings, 12 notes), merged to epic branch (commit de7617f)
- TICKET-015-05 status → `done` (5 pts completed, cumulative 5/10 pts)
- TICKET-015-06 and TICKET-015-07 dependencies met — both → `ready`
- TICKET-015-06 dispatched to DEV for implementation

### Interval 3
- TICKET-015-06 DEV implementation completed, submitted for CO review
- SettingsMenuState created with sensitivity/volume +/- controls, Back button
- MainMenuState wired to show SettingsMenuState (no longer placeholder)
- PlayerControlState reads sensitivity from GameSettings instead of hardcoded constant
- 47 structural tests created (SettingsMenuStateTest)

### Interval 4
- TICKET-015-06 CO review approved (0 findings, 6 notes), merged to epic branch (commit d4a087a)
- TICKET-015-06 status → `done` (3 pts completed, cumulative 8/10 pts)
- TICKET-015-07 dispatched to DEV for implementation (last ticket!)

### Interval 5
- TICKET-015-07 DEV implementation completed, CO review approved (0 findings, 1 note), merged to epic branch (commit 0fbceb0)
- TICKET-015-07 status → `done` (2 pts completed, cumulative 10/10 pts)
- All 7 EPIC-015 tickets complete — epic branch ready for integration to main

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- TICKET-015-05: Game Reset — Detach/Reattach Gameplay AppStates (5 pts)
- TICKET-015-06: SettingsMenuState — Mouse Sensitivity & Master Volume (3 pts)
- TICKET-015-07: Death Screen Buttons — Restart, Return to Menu, Quit to Desktop (2 pts)

### Not Completed
- _None — all 3 tickets completed_

### Velocity
- **Planned**: 10 points
- **Completed**: 10 points

## Retrospective

### What went well
- All 3 tickets completed with 0 must-fix and 0 should-fix findings — perfect review scores continue from Sprint 008-01
- T5 (Game Reset, 5 pts — highest risk) completed cleanly; SA's detach/reattach pattern guidance proven correct
- T6 and T7 benefited from established menu patterns (MainMenuState/PauseMenuState as templates)
- Full game loop now works: main menu → start → play → pause → resume/quit to menu → settings → death → restart

### What could improve
- T7 discovered that HudState's `update()` doesn't run when disabled (DEAD state) — ticket assumed buttons would show in update(). The workaround (onDisable detection) works but was not anticipated in the ticket description. Better ticket technical notes for edge cases around AppState disable timing.

### Action items
- Document gameplay AppState disable-timing edge case as a knowledge item (SM)
- Future tickets modifying gameplay AppStates in DEAD state should note that update() won't run (SM)

## Sprint Learnings

### Estimation accuracy

- All 3 tickets completed at or under estimates. T5 (5 pts, highest risk) completed cleanly. No re-estimation needed across entire PI-008. Total PI velocity: 23/23 pts planned, 23/23 pts delivered.

### Capacity & planning

- 10/13 capacity used (10 pts committed of 13 capacity). Sprint completed within 5 intervals. No unplanned interruptions.

### Collaboration observations

- 7/7 CO reviews across both sprints had 0 must-fix and 0 should-fix findings — exceptional code quality
- DEV's pattern reuse (T3→T4, T4→T6, T6→T7) accelerated delivery of later tickets
- SA's upfront ADR-011 guidance prevented architectural issues, especially for T5 (game reset)

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-015-05 | Track detachable AppStates by instance reference, not class lookup — StateManager doesn't know them after detach | Yes — candidate KL-028 |
| TICKET-015-05 | BulletAppState is infrastructure — attach once, never detach | No (covered by ADR-011) |
| TICKET-015-06 | Math.round(value * 10f) / 10f prevents floating-point display drift on +/- operations | No (general Java knowledge) |
| TICKET-015-06 | Menu state coordination: setEnabled(false/true) + onEnable/onDisable for UI swap | No (similar to T4 learning, candidate KL-027) |
| TICKET-015-07 | Gameplay AppStates in DEAD state: update() doesn't run — use onDisable() to detect DEAD and show UI | Yes — candidate KL-029 |
| TICKET-015-07 | ActionListener fires regardless of AppState enabled state — gate with visibility flag | Yes — consolidate with KL-029 |

### Promoted to KNOWLEDGE.md

- _KL-027 (always-enabled menu states + UI visibility), KL-028 (instance tracking for detachable states), KL-029 (disabled AppState timing) — candidates for PI retro promotion_

---

**Managed by**: SM
