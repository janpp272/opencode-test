# Code Review: CR-004 — Enemy head detached from body & orientation not following travel direction

## Review Type: `hotfix`
## Reference: CR-004
## Title: Enemy head detached from body & enemy orientation not following travel direction
## Status: `approved`
## Reviewed by: CO
## Date: 2026-02-23

## Branch Under Review

- **Branch**: `hotfix/CR-004`
- **Target**: `main`

## Learnings Verification

- [x] **Learnings section filled in**: DEV has recorded thorough learnings in CR-004.md covering root cause analysis, prevention, detection, and process insights. Two knowledge items promoted to KNOWLEDGE.md. Learnings are substantive and well-written.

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

| # | File | Line(s) | Issue | Assigned To |
|---|------|---------|-------|------------|
| 1 | `CirclePatrolControl.java` | 133-134 | **~~Stale Javadoc~~** ✅ **Resolved in `388fec4`**: Javadoc now correctly describes `{@code -angle}` formula with jME3 +Z-forward context. | DEV |

### Should Fix (recommended)

| # | File | Line(s) | Issue | Assigned To |
|---|------|---------|-------|------------|
| 1 | `CirclePatrolControlTest.java` | 296 | **~~Stale section header comment~~** ✅ **Resolved in `388fec4`**: Section header now reads `// Source-level — tangent direction (-angle)`. | DEV |

### Notes (informational)

- **Head gap fix is clean and correct**: `HEAD_CENTER_Y` reduced from `1.6f` to `1.4f`. Head (0.4 units tall) now spans y=1.2 to y=1.6, bottom flush with body top at y=1.2. The vertical layout comment was correctly updated to reflect the new total height of 1.6 units.
- **Orientation fix math is correct**: At patrol angle θ, position is `(cos(θ), 0, sin(θ))` relative to center, tangent is `(-sin(θ), 0, cos(θ))`. jME3's default forward is +Z. Rotating +Z by `-θ` around Y gives `(sin(-θ), 0, cos(-θ)) = (-sin(θ), 0, cos(θ))` — correct. The inline code comment (lines 155-162) explains the derivation clearly.
- **Unused `Math.PI` reference removed**: The old formula used `(float) Math.PI / 2f`; since `Math.PI` is in `java.lang`, no explicit import existed. The reference was cleanly removed from the code with no leftover dead code.
- **Test update is appropriate**: `sourceUsesNegatedAngleForTangentDirection` correctly verifies the new formula by asserting `content.contains("-angle")`. The test comment explains the mathematical justification.
- **`./gradlew check` passed**: BUILD SUCCESSFUL — all tests pass (4 tasks, 4 up-to-date).
- **Fix is minimal**: Only 3 files changed, 19 insertions / 11 deletions. All changes are directly related to the two bugs. No scope creep.
- **No SA consultation needed**: Fix is a constant value adjustment and math correction with no architectural impact.
- **Re-review (388fec4)**: Both review items resolved. Javadoc on `controlUpdate` now correctly describes `{@code -angle}` with jME3 +Z-forward context. Test section header updated to `(-angle)`. No other changes — diff is 4 lines across 2 files (documentation only). `./gradlew check` → BUILD SUCCESSFUL.

## Integration Decision

- [x] **Approved**: Ready to merge (hotfix→main)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

**Note**: CO must not approve if the Learnings Verification checkbox above is unchecked.

## Integration Record

- **Merged to**: `main`
- **Merge date**: 2026-02-23
- **Merge commit**: `01e1a37`
- **Branch deleted**: Yes (`hotfix/CR-004` deleted after merge)

## Learnings

### Recurring issues observed

- **Stale comments after bug fixes**: This is a recurring pattern — when fixing math or logic, developers update the inline code comments but miss the method-level Javadoc and test section headers. This was also observed indirectly in CR-003 where source-level tests can codify incorrect implementations. Comments at multiple levels (Javadoc, inline, test headers) must all be updated in sync.

### Conventions to reinforce or establish

- **Comment audit on every change**: When modifying a formula or constant, DEV should search the file for all references to the old value/formula in comments, Javadoc, and related test files. A simple text search for the old pattern (e.g., `PI/2`) would have caught both stale comments.

### Structural observations

- The fix demonstrates good separation of concerns — `BlockCharacterFactory` layout constants are independent of `CirclePatrolControl` rotation logic, and the two bugs could be fixed independently without interaction. The scene graph composition (parent Y rotation + child X rotation for walk animation) works correctly without changes, confirming jME3's local-space transform composition.

### Promoted to KNOWLEDGE.md

- None (DEV already promoted the relevant jME3 coordinate system and transform composition learnings)

---

**Reviewed by**: CO
**SA consulted**: No (fix is a constant adjustment and math correction with no architectural impact)
