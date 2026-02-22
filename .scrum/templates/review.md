# Code Review: <SCOPE>

<!-- CO creates ONE review document per ticket branch (for epics) or per hotfix branch.
     File naming:
       - Epic ticket reviews: TICKET-NNN-MM-review.md
       - Hotfix reviews: CR-NNN-review.md
     Each review covers a single branch. This ensures clear 1:1 traceability
     between branches and review decisions. -->

## Review Type: `epic-ticket` | `hotfix`
## Reference: TICKET-<NNN>-<MM> | CR-<NNN>
## Epic: EPIC-<NNN> _(epic-ticket reviews only)_
## Title: _Ticket or CR/bug title_
## Status: `pending` | `approved` | `changes-requested`
## Reviewed by: CO
## Date: YYYY-MM-DD

## Branch Under Review

- **Branch**: `ticket/EPIC-<NNN>-<MM>` | `hotfix/CR-<NNN>`
- **Target**: `epic/EPIC-<NNN>` | `main`

## Learnings Verification

<!-- CO must verify that DEV has filled in the Learnings section of the ticket or
     CR/bug before approving. An empty or template-only Learnings section blocks approval. -->

- [ ] **Learnings section filled in**: DEV has recorded learnings in the ticket/CR-bug (not blank/template-only)

## Review Checklist

### Code Cleanliness
- [ ] Code is consistently formatted
- [ ] Naming conventions are followed (variables, functions, files, modules)
- [ ] No commented-out code left behind
- [ ] No debug/console output left in production code
- [ ] Functions and modules have clear, single responsibilities

### Completeness
- [ ] No missing files or imports
- [ ] No dead code or unused dependencies
- [ ] All new files are properly referenced/exported
- [ ] Configuration files are updated where needed

### Test Coverage
- [ ] Tests exist for new functionality
- [ ] Test files follow project test conventions
- [ ] No test files are missing or empty stubs

### Code Organization
- [ ] File/folder structure follows project conventions
- [ ] No files in wrong directories
- [ ] Module boundaries are respected

### Project Health
- [ ] `.gitignore` is up to date
- [ ] No secrets, credentials, or sensitive data committed
- [ ] No unnecessarily large files committed

### Hotfix-Specific (hotfix reviews only)
- [ ] Fix is minimal and focused — no unrelated changes
- [ ] Fix does not introduce new patterns or dependencies without SA consultation
- [ ] Regression test exists for the specific bug being fixed

## Findings

### Must Fix (blocks integration)

| # | File | Line(s) | Issue | Assigned To |
|---|------|---------|-------|------------|
| 1 | _path_ | _lines_ | _description_ | _DEV_ |

### Should Fix (recommended)

| # | File | Line(s) | Issue | Assigned To |
|---|------|---------|-------|------------|
| 1 | _path_ | _lines_ | _description_ | _DEV_ |

### Notes (informational)

- _Observations, suggestions for future improvement_

## Integration Decision

- [ ] **Approved**: Ready to merge (ticket→epic for epic-ticket reviews, hotfix→main for hotfix reviews)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

**Note**: CO must not approve if the Learnings Verification checkbox above is unchecked.

## Integration Record

- **Merged to**: `epic/EPIC-<NNN>` | `main`
- **Merge date**: YYYY-MM-DD
- **Merge commit**: _hash_
- **Branch deleted**: Yes / No

## Learnings

<!-- REQUIRED before closing the review. See KNOWLEDGE-SHARING.md -->
<!-- CO records code quality observations and patterns. -->
<!-- If a learning applies broadly, also add it to KNOWLEDGE.md -->
<!-- For trivial reviews (1-2 point tickets with no surprises), a single sentence is acceptable. -->

### Recurring issues observed

- _Code quality issues seen across multiple tickets in this epic (or similar past hotfixes)_

### Conventions to reinforce or establish

- _Patterns that should become standard, or violations that keep recurring_

### Structural observations

- _Insights about code organization, module boundaries, or project structure_

### Promoted to KNOWLEDGE.md

- _Reference (if any learnings were promoted)_ | _None_

---

**Reviewed by**: CO
**SA consulted**: Yes / No (reason: _if yes_)
