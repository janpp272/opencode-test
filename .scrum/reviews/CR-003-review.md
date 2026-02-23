# Code Review: CR-003 — Player movement non-functional

## Review Type: `hotfix`
## Reference: CR-003
## Title: Player movement non-functional — speed ~60x too slow due to double tpf scaling
## Status: `approved`
## Reviewed by: CO
## Date: 2026-02-23

## Branch Under Review

- **Branch**: `hotfix/CR-003`
- **Target**: `main`

## Learnings Verification

- [x] **Learnings section filled in**: DEV has recorded learnings in the CR-bug. Note: Root cause analysis, Prevention, and Detection subsections contain placeholder text ("_Pending resolution_"); however, the Process insights subsection contains substantive content. Given S1-blocker urgency with immediate integration protocol, this is accepted with the expectation that DEV completes the remaining learnings subsections post-resolution.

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

### Hotfix-Specific (hotfix reviews only)
- [x] Fix is minimal and focused — no unrelated changes
- [x] Fix does not introduce new patterns or dependencies without SA consultation
- [x] Regression test exists for the specific bug being fixed

## Findings

### Must Fix (blocks integration)

_None._

### Should Fix (recommended)

| # | File | Line(s) | Issue | Assigned To |
|---|------|---------|-------|------------|
| 1 | `.scrum/cr-bugs/CR-003.md` | 115-125 | Learnings subsections (Root cause analysis, Prevention, Detection) still contain placeholder text "_Pending resolution_". DEV should complete these post-integration. | DEV |

### Notes (informational)

- **Fix is minimal and correct**: Only 2 lines changed in production code (`PlayerControlState.java` lines 300, 317), removing `* tpf` from both `setWalkDirection()` call sites. These are the only two `setWalkDirection()` calls in the entire source tree — completeness verified.
- **Tests are well-structured**: Both `AccelerationTest.sourceUsesCurrentSpeedWithoutTpf()` and `AirborneMovementTest.sourceUsesAirborneSpeedWithoutTpf()` now use dual assertions: `assertTrue` for the correct pattern (`.mult(currentSpeed)` / `.mult(airborneSpeed)`) and `assertFalse` for the incorrect pattern (`currentSpeed * tpf` / `airborneSpeed * tpf`). This prevents regression in both directions.
- **KNOWLEDGE.md correction is accurate**: KL-018 now correctly documents that `setWalkDirection()` must NOT use tpf scaling, with clear explanation of why and when tpf scaling IS correct (manual `setLocalTranslation()` movement). The correction date and CR reference are documented.
- **No remaining `* tpf` in walk direction context**: `rg 'Speed \* tpf'` confirms zero matches in production code. The only remaining references are in test assertions (`assertFalse`) that correctly verify the pattern is absent.
- **`./gradlew check` passed**: All tests pass (BUILD SUCCESSFUL).
- **Application launched successfully**: `./gradlew run` started without errors. All AppStates initialized correctly (MapState, PlayerInputState, PlayerControlState, InventoryState, WeaponState, HudState, DebugState).
- **Commit messages follow convention**: Both the game commit (`[CR-003] Fix player movement...`) and parent repo commit (`[CR-003] Correct KL-018...`) use the correct `[CR-NNN]` prefix with descriptive messages and detailed bodies.
- **No active epic branches**: No propagation needed after integration.

## Integration Decision

- [x] **Approved**: Ready to merge (hotfix→main)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

## Integration Record

- **Merged to**: `main`
- **Merge date**: _Pending_
- **Merge commit**: _Pending_
- **Branch deleted**: _Pending_

## Learnings

### Recurring issues observed

- Knowledge base entries that are written based on assumptions rather than verified API documentation can propagate incorrect patterns into both code and tests, creating self-reinforcing bugs. This is the second time a knowledge entry has needed correction (KL-018). Consider establishing a verification step for new KL entries.

### Conventions to reinforce or establish

- Tests that assert source code patterns (source-reading tests) are powerful for enforcing invariants but are double-edged: if the asserted pattern is wrong, the test enforces the bug. These tests should always be paired with behavioral verification where possible.

### Structural observations

- The fix is appropriately scoped — only the 2 affected lines plus their corresponding test assertions were changed. No unnecessary refactoring or scope creep.

### Promoted to KNOWLEDGE.md

- None (KL-018 correction was already handled as part of the fix itself)

---

**Reviewed by**: CO
**SA consulted**: No (fix is a minimal 2-line correction with no architectural impact)
