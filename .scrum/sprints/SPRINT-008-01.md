# SPRINT-008-01

## Status: `completed`
## Duration: 1 sprint interval

## Sprint Goal

Establish game state management foundation (GameManager, GameState, GameSettings), build reusable MenuButton, implement MainMenuState and PauseMenuState — game boots into menu and supports ESC pause/resume.

## Capacity

| Developer | Available Intervals | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-015-01 | GameManager AppState, GameState Enum & GameSettings POJO | 5 | DEV | `done` | None |
| TICKET-015-02 | MenuButton Utility Class | 2 | DEV | `done` | None |
| TICKET-015-03 | MainMenuState — Start, Settings, Quit | 3 | DEV | `done` | TICKET-015-01, TICKET-015-02 |
| TICKET-015-04 | PauseMenuState — ESC Toggle, Resume, Quit to Menu, Quit to Desktop | 3 | DEV | `done` | TICKET-015-01, TICKET-015-02, TICKET-015-03 |

**Total committed**: 13 story points

## Execution Log

### Interval 1
- TICKET-015-01 DEV implementation completed, CO review approved, merged to epic branch
- GameManager, GameState enum, GameSettings POJO created. Main.java modified (ESC mapping deleted, GameManager registered). PlayerControlState cursor calls removed.
- TICKET-015-01 status → `done` (5 pts completed)
- TICKET-015-02 DEV implementation completed, submitted for CO review
- MenuButton utility class created in com.fps.menu with Quad+BitmapText+2D hit-testing

### Interval 2
- TICKET-015-02 CO review approved (0 findings), merged to epic branch (commit 98c9c21)
- TICKET-015-02 status → `done` (2 pts completed, cumulative 7/13 pts)
- TICKET-015-03 dependencies met (T1, T2 both done) — status → `ready`
- TICKET-015-03 dispatched to DEV for implementation

### Interval 3
- TICKET-015-03 DEV implementation completed, submitted for CO review
- MainMenuState created in com.fps.menu with Start/Settings/Quit buttons and title
- GameManager modified: boot state changed to MAIN_MENU, added startGame()/returnToMainMenu() methods
- Main.java stripped of gameplay AppState attachments — now only GameManager + MainMenuState
- 30+ structural tests created (MainMenuStateTest), existing tests updated for refactored boot flow
- ./gradlew check passes, app launches into main menu correctly

### Interval 4
- TICKET-015-03 CO review approved (0 findings, 12 informational notes), merged to epic branch (commit 06e4bf4)
- TICKET-015-03 status → `done` (3 pts completed, cumulative 10/13 pts)
- TICKET-015-04 dependencies met (T1, T2, T3 all done) — status → `ready`
- TICKET-015-04 dispatched to DEV for implementation

### Interval 5
- TICKET-015-04 DEV implementation completed, submitted for CO review
- PauseMenuState created with ESC toggle, Resume/Quit to Menu/Quit to Desktop buttons
- Always-enabled approach with manual UI attach/detach via uiAttached flag
- 37 structural tests created (PauseMenuStateTest)
- Main.java updated to register PauseMenuState after GameManager

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- TICKET-015-01: GameManager AppState, GameState Enum & GameSettings POJO (5 pts)
- TICKET-015-02: MenuButton Utility Class (2 pts)
- TICKET-015-03: MainMenuState — Start, Settings, Quit (3 pts)
- TICKET-015-04: PauseMenuState — ESC Toggle, Resume, Quit to Menu, Quit to Desktop (3 pts)

### Not Completed
- _None — all 4 tickets completed_

### Velocity
- **Planned**: 13 points
- **Completed**: 13 points

## Retrospective

### What went well
- All 4 tickets completed with 0 must-fix and 0 should-fix findings across all CO reviews — very clean code quality
- MenuButton abstraction (T2) paid off immediately in T3 and T4 — buttons took ~3 lines each
- Sequential dependency chain (T1→T2→T3→T4) flowed smoothly without blockers
- Pattern reuse: T3 (MainMenuState) became a reference template for T4 (PauseMenuState)

### What could improve
- T3 had unexpectedly wide test ripple (5 test files updated) due to moving gameplay state registration from Main→GameManager — should account for cross-test dependencies in estimates
- T1 and T2 could have parallelized (no dependencies between them) but were done sequentially

### Action items
- When tickets move registration responsibility between classes, add +1 point buffer for test file updates (SM)
- Consider parallelizing independent tickets within same sprint to improve throughput (SM)

## Sprint Learnings

### Estimation accuracy

- All 4 tickets completed at or under their estimates. No re-estimation required. T3 (3 pts) had slightly more test update work than expected (5 existing test files modified) but still fit within the estimate.

### Capacity & planning

- 13/13 points completed — capacity was realistic. No unplanned interruptions.

### Collaboration observations

- DEV→CO handoffs were smooth — 0 findings across all 4 reviews indicates strong alignment on conventions
- GameManager + MainMenuState + PauseMenuState form a clean layered architecture per ADR-011

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-015-01 | GameManager boots in PLAYING initially (changed to MAIN_MENU in T3) — temporary scaffolding pattern | No (ticket-specific) |
| TICKET-015-02 | BitmapText renders from top-left; hover state tracking avoids redundant material changes | No (documented in ticket) |
| TICKET-015-02 | KL-026 applied to Javadoc — third confirmation of the pattern | No (already KL-026) |
| TICKET-015-03 | Moving state attachment responsibility triggers wide test ripple — grep all test files | No (ticket-specific) |
| TICKET-015-03 | GameManager.GAMEPLAY_STATES lists 9 classes; BulletAppState attached separately | No (implementation detail) |
| TICKET-015-04 | Always-enabled menu states managing key listeners need separate UI visibility (uiAttached flag) vs AppState enable/disable | Yes — candidate for KL-027 |

### Promoted to KNOWLEDGE.md

- _TICKET-015-04 learning about always-enabled menu states — candidate KL-027, to be promoted at PI retro_

---

**Managed by**: SM
