# Code Review: TICKET-015-05

## Review Type: `epic-ticket`
## Reference: TICKET-015-05
## Epic: EPIC-015
## Title: Game Reset — Detach/Reattach Gameplay AppStates
## Status: `approved`
## Reviewed by: CO
## Date: 2026-02-24

## Branch Under Review

- **Branch**: `ticket/EPIC-015-05`
- **Target**: `epic/EPIC-015`

## Learnings Verification

- [x] **Learnings section filled in**: DEV has recorded substantive learnings across all subsections — SA's detach/reattach guidance, instance tracking over class-based lookups, BulletAppState persistence simplifying reset, reverse-order detach pattern. "What didn't work" notes the original BulletAppState detach bug, class-based getState failure, and missing GameManager death notification. "For future reference" captures instance vs class tracking, BulletAppState as infrastructure, and the null-check guard on BulletAppState.

## Review Checklist

### Code Cleanliness
- [x] Code is consistently formatted
- [x] Naming conventions are followed (variables, functions, files, modules)
- [x] No commented-out code left behind
- [x] No debug/console output left in production code
- [x] Functions and modules have clear, single responsibilities

### Completeness
- [x] No missing files or imports
- [x] No dead code or unused dependencies
- [x] All new files are properly referenced/exported
- [x] Configuration files are updated where needed

### Test Coverage
- [x] Tests exist for new functionality
- [x] Test files follow project test conventions
- [x] No test files are missing or empty stubs

### Code Organization
- [x] File/folder structure follows project conventions
- [x] No files in wrong directories
- [x] Module boundaries are respected

### Project Health
- [x] `.gitignore` is up to date
- [x] No secrets, credentials, or sensitive data committed
- [x] No unnecessarily large files committed

## Findings

### Must Fix (blocks integration)

_None._

### Should Fix (recommended)

_None._

### Notes (informational)

- GameManager.java was significantly refactored (166 insertions, 50 deletions) but the changes are clean, focused, and well-documented. The major rewrite replaces the old approach (class-based `getState()` lookups for batch enable/disable, BulletAppState detach on quit) with instance-tracked attach/detach via `attachedGameplayStates`. This is a correct architectural improvement — class-based lookups fail after detach since the StateManager no longer knows about detached states.
- **BulletAppState exclusion verified** (AC-02): `startGame()` uses a null-check guard (`getState(BulletAppState.class) == null`) to attach BulletAppState only on first boot. `returnToMainMenu()` does NOT reference BulletAppState in code — the physics engine persists across all game states. The `GAMEPLAY_STATES` list correctly excludes BulletAppState. Test `gameplayStatesDoesNotContainBulletAppState` and `bulletAppStatePersistsAcrossReset` verify this structurally.
- **Attach order verified** (AC-03): `attachGameplayStates()` creates fresh instances in the exact dependency order: MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → EnemyState → PlayerHealthState → HudState → DebugState. This matches the original Main.java registration order and the `GAMEPLAY_STATES` constant. Test `attachGameplayStatesUsesCorrectDependencyOrder` verifies all 9 pairwise ordering constraints.
- **Detach order verified**: `detachGameplayStates()` iterates `attachedGameplayStates` in reverse (from `size() - 1` down to `0`), ensuring DebugState is detached first and MapState last. Test `detachGameplayStatesUsesReverseOrder` verifies the reverse loop structure.
- **PlayerHealthState death notification** (AC-06): `triggerDeath()` now includes step 5 — looks up GameManager via `getState(GameManager.class)` with null-safety guard, then calls `requestState(GameState.DEAD)`. This enables cursor visibility on death and future death screen buttons. Two new imports added: `GameManager` and `GameState`. Four new tests in PlayerHealthStateTest verify the import, lookup, and `requestState(GameState.DEAD)` call.
- **Instance tracking** (AC-08): `attachedGameplayStates` is a `private final List<AppState>` cleared and repopulated during `attachGameplayStates()`, cleared after `detachGameplayStates()`. `getAttachedGameplayStates()` returns `Collections.unmodifiableList()` — test verifies `UnsupportedOperationException` on modification. `applyGameplayStates()` now iterates over `attachedGameplayStates` (tracked instances) instead of `GAMEPLAY_STATES` (class lookups), which is correct since after detach the old class-based approach would fail.
- **Javadoc updated**: Class-level Javadoc on GameManager comprehensively documents the reset lifecycle, BulletAppState persistence, KL-019 physics cleanup, and `attachedGameplayStates` tracking. Method-level Javadoc on `startGame()`, `returnToMainMenu()`, `attachGameplayStates()`, `detachGameplayStates()`, and `triggerDeath()` all updated to reflect the new behavior.
- **KL-026 compliance**: The `bulletAppStatePersistsAcrossReset` test correctly filters out comment/Javadoc lines before checking for BulletAppState references in `returnToMainMenu()` code. The `playerControlStateDoesNotCallSetCursorVisible` test similarly filters comments.
- **KL-005 compliance**: All 15 new tests in GameManagerTest and 4 new tests in PlayerHealthStateTest are structural/reflective or source-level — no jME rendering pipeline required.
- **Test coverage**: 15 new tests in GameManagerTest covering: `getAttachedGameplayStates` method signature, dependency order verification (full 9-element ordering), `attachedGameplayStates` field existence/modifiers, empty initial state, unmodifiable list, `attachGameplayStates`/`detachGameplayStates` method existence, `startGame` calls `attachGameplayStates`, `returnToMainMenu` calls `detachGameplayStates`, BulletAppState persistence across reset, BulletAppState null-check guard, reverse detach order, all 9 states in attach method, correct attach dependency order, and `applyGameplayStates` uses tracked instances. 4 new tests in PlayerHealthStateTest covering: GameManager import, GameState import, `requestState(GameState.DEAD)` call, and GameManager lookup.
- Total test count: 843 tests pass (BUILD SUCCESSFUL).
- Application launch verified: game boots into MAIN_MENU state with correct initialization sequence (GameManager → PauseMenuState → MainMenuState). Start button transitions to PLAYING with all 9 gameplay AppStates initialized in correct dependency order. ESC pause/resume cycle works correctly. Log output confirms "Attached 9 gameplay AppStates in dependency order".
- Single commit with correct prefix: `[TICKET-015-05] Implement game reset via detach/reattach gameplay AppStates`.

## Integration Decision

- [x] **Approved**: Ready to merge (ticket→epic for epic-ticket reviews)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

## Integration Record

- **Merged to**: `epic/EPIC-015`
- **Merge date**: 2026-02-24
- **Merge commit**: de7617f
- **Branch deleted**: Yes

## Learnings

### Recurring issues observed

- None — this is the fifth ticket in EPIC-015 and maintains the same high quality level. The pattern of source-level tests with KL-026 compliant comment filtering is now well-established.

### Conventions to reinforce or establish

- Instance tracking (`attachedGameplayStates`) over class-based `getState()` lookups is the correct pattern for managing dynamically attached/detached AppStates. Once an AppState is detached, `getState(Class)` returns null — any code that needs to reference detached states must use tracked instances. This should be the standard approach for any future dynamic AppState management.
- BulletAppState as infrastructure: attach once during first `startGame()`, never detach. The null-check guard pattern (`getState(BulletAppState.class) == null`) ensures idempotent behavior across restart cycles.

### Structural observations

- GameManager has evolved from a simple state machine (TICKET-015-01) to a full lifecycle coordinator. It now owns three distinct responsibilities: state transitions, cursor management, and gameplay AppState lifecycle (attach/detach/enable/disable). These responsibilities are cleanly separated into distinct methods with clear single purposes.
- The `attachGameplayStates()`/`detachGameplayStates()` pair mirrors the constructor/destructor pattern — attach in forward dependency order, detach in reverse. This is a natural and reliable pattern for managing dependency chains.

### Promoted to KNOWLEDGE.md

- _None_

---

**Reviewed by**: CO
**SA consulted**: No (implementation follows SA's pre-existing EPIC-015 consultation guidance exactly — detach/reattach pattern, BulletAppState persistence, reverse teardown order, fresh instances for clean state. No new architectural decisions needed.)
