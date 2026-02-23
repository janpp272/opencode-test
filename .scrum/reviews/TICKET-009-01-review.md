# Code Review: TICKET-009-01

## Review Type: `epic-ticket`
## Reference: TICKET-009-01
## Epic: EPIC-009
## Title: Base Speed, Sprint/Sneak Input Mappings and Processing
## Status: `approved`
## Reviewed by: CO
## Date: 2026-02-23

## Branch Under Review

- **Branch**: `ticket/EPIC-009-01`
- **Target**: `epic/EPIC-009`

## Learnings Verification

- [x] **Learnings section filled in**: DEV has recorded learnings in the ticket (substantive entries in "What worked well", "What didn't work / surprised me", and "For future reference" sections)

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

- This ticket operates on a codebase where EPIC-009 was previously fully integrated into `main` (tickets 01, 02, 03). The ticket branch correctly scopes changes to only TICKET-009-01 functionality by removing acceleration/deceleration code (`ACCEL_RATE`, `DECEL_RATE`, `currentSpeed`, `moveToward()`) and airborne lockout code (`airborneDirection`, `airborneSpeed`, `wasOnGround`, grounded/airborne branching) that belong to TICKET-009-02 and TICKET-009-03 respectively.
- The removal of the `isOnGround()` jump guard is correct — that guard belongs to TICKET-009-03 (airborne lockout), not this ticket. Jump behavior reverts to unrestricted (jump anytime) until TICKET-009-03 re-adds the guard.
- The deleted test files (`AccelerationTest.java`, `AirborneMovementTest.java`) are correctly scoped to TICKET-009-02 and TICKET-009-03 — they will be re-added when those tickets are implemented on this epic branch.
- `PlayerInputState.java` is unchanged from `main` — the sprint/sneak mappings (`MAPPING_SPRINT`, `MAPPING_SNEAK`), `ALL_MAPPINGS` inclusion, `KeyTrigger` bindings for `KEY_LSHIFT`/`KEY_LCONTROL`, and cleanup via `ALL_MAPPINGS` iteration were already correct on `main`.
- No `loadTexture()`, `loadModel()`, or `loadAsset()` calls in changed files — no asset path verification needed (KL-012 satisfied trivially).
- `SprintSneakTest.java` provides comprehensive structural/reflective coverage per KL-005: constant values (AC-01, AC-05), computed speeds (AC-02, AC-03), mapping declarations and `ALL_MAPPINGS` membership (AC-06), key bindings via source-level checks, sprint/sneak boolean fields, sprint-before-sneak priority ordering (AC-04), and `onAction` handling (AC-07).
- Sprint priority logic follows ADR-007 Decision 5 exactly: `if (sprint) → else if (sneak) → else walk`.
- All three constants (`MOVE_SPEED`, `SPRINT_MULTIPLIER`, `SNEAK_MULTIPLIER`) are correctly declared as `public static final float` per AC-05/REQ-009-12.
- The variable rename from `desiredDirection` to `walkDirection` is a clean simplification matching the removal of the grounded/airborne branching.
- `tpf` scaling is correctly applied: `walkDirection.multLocal(targetSpeed * tpf)` — frame-rate-independent per KL-018.

## Integration Decision

- [x] **Approved**: Ready to merge (ticket→epic)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

## Integration Record

- **Merged to**: `epic/EPIC-009`
- **Merge date**: 2026-02-23
- **Merge commit**: `3f216e8`
- **Branch deleted**: Yes

## Learnings

### Recurring issues observed

- None for this review.

### Conventions to reinforce or establish

- The pattern of scoping ticket branches to remove out-of-scope code from a previously-integrated codebase works well. Each ticket branch should contain only its own scope, even when `main` already has later work integrated. This ensures clean incremental review.

### Structural observations

- The separation between `PlayerInputState` (mapping declarations) and `PlayerControlState` (input processing) continues to be clean and well-maintained. Sprint/sneak follows the exact same pattern as WASD and jump.
- Test file naming (`SprintSneakTest.java`) clearly associates with the feature being tested rather than the class being modified, which is appropriate when a single feature spans two source files.

### Promoted to KNOWLEDGE.md

- None

---

**Reviewed by**: CO
**SA consulted**: No (implementation follows ADR-007 guidance exactly, no structural changes)
