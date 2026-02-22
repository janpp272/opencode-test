# CR/Bug Hotfix Workflow

This is the **secondary workflow** for change requests (CRs) and bugs that bypass
the normal epic-based engineering process. These are issues that need to be addressed
outside of planned epic work — typically defects in production, urgent corrections,
or small isolated changes.

## When to Use This Workflow

- Bug reports against code already on `main`
- Change requests that are too small or too urgent to warrant an epic
- Production incidents
- Regressions discovered after an epic was integrated

**Do NOT use this workflow for**: New features, large refactors, or anything that
should be planned as an epic. When in doubt, PO decides.

## Severity Levels

PO assigns one of the following severities after analyzing the issue:

| Severity | Meaning | Response Time | Routing |
|----------|---------|--------------|---------|
| **S1 — Blocker** | System down, data loss, no workaround | Immediate | PO -> DEV (direct) |
| **S2 — Critical** | Major feature broken, workaround exists but painful | Same day | PO -> DEV (direct) |
| **S3 — Major** | Feature impaired but functional, moderate impact | Next sprint | PO -> SM -> DEV |
| **S4 — Minor** | Cosmetic, low impact, minor inconvenience | Backlog | PO -> SM -> DEV |

### Severity Classification Rules

S1 and S2 bypass sprint planning and pull DEV from planned work. To prevent abuse
of this fast-track:

1. **S1 requires observable system impact**: The system must be down, losing data, or
   completely unusable. "Could potentially cause data loss" is not S1 — actual or
   imminent data loss is.
2. **S2 requires a broken major feature**: A core user-facing feature must be
   non-functional or severely degraded. A workaround must exist but be unreasonable
   for sustained use.
3. **SM may challenge severity**: If SM believes a severity is misclassified (e.g., an
   S2 that looks like S3), SM raises this with PO. PO must provide justification or
   reclassify. SM documents the challenge and outcome in the CR/bug report.
4. **Post-resolution review**: At sprint retrospective, SM reviews all S1/S2 items
   from the sprint and validates whether the severity was appropriate. Patterns of
   over-classification are discussed and addressed.
5. **Reclassification**: PO may downgrade severity at any time. Upgrading from S3/S4
   to S1/S2 after initial classification requires PO to document what changed.

## Routing Logic

### S1/S2: Direct Assignment (PO -> DEV)

For blocker and critical issues, speed is paramount. The normal sprint process
would introduce unacceptable delay.

1. PO analyzes the issue and assigns severity S1 or S2
2. PO creates a CR/bug report in `.scrum/cr-bugs/CR-<NNN>.md`
3. PO checks DEV availability (see DEV Availability below) and assigns to an available DEV
4. **PO notifies CO** (via `@co`) to create a hotfix branch from `main`
5. PO notifies SM (via `@sm`) that a DEV has been pulled from sprint work (SM adjusts sprint capacity)
6. CO creates the hotfix branch: `hotfix/CR-<NNN>`
7. DEV implements the fix on the hotfix branch
8. DEV tests the fix and updates the CR/bug status
9. CO reviews the fix (using the review template — see [templates/review.md](templates/review.md))
10. **PO acceptance**:
    - **S1 (Blocker)**: CO integrates immediately after review approval. PO performs **post-integration verification** within 4 hours and updates the CR/bug acceptance fields. If verification fails, CO rolls back and the fix re-enters step 7.
    - **S2 (Critical)**: PO validates the fix against acceptance criteria **before** CO integrates. PO marks the CR/bug as `accepted` or `rejected`. If rejected, DEV addresses feedback and the fix re-enters step 7.
11. CO integrates the hotfix branch into `main`
12. CO creates a version tag on the merge commit: `v<MAJOR>.<MINOR>.<PATCH>` (incrementing PATCH). See [BRANCHING.md](BRANCHING.md) Release Tagging section.
13. CO propagates `main` to active epic branches (see Hotfix-to-Epic Propagation below)
14. SM records the impact on the current sprint

### S3/S4: Sprint-Managed (PO -> SM -> DEV)

For major and minor issues, the fix can wait for normal sprint mechanics.
SM manages prioritization within the sprint to avoid disrupting planned work.

1. PO analyzes the issue and assigns severity S3 or S4
2. PO creates a CR/bug report in `.scrum/cr-bugs/CR-<NNN>.md`
3. PO hands the report to SM (via `@sm`)
4. SM writes acceptance criteria and estimates story points
5. SM schedules the CR/bug into the current or next sprint
6. SM notifies CO (via `@co`) to create a hotfix branch from `main`
7. CO creates the hotfix branch: `hotfix/CR-<NNN>`
8. DEV picks up the CR/bug as a normal sprint item
9. DEV implements the fix on the hotfix branch
10. CO reviews the fix (using the review template)
11. **PO acceptance**: PO validates the fix against acceptance criteria. PO marks the CR/bug as `accepted` or `rejected`. If rejected, PO documents what is missing and the fix re-enters step 9.
12. CO integrates the hotfix branch into `main`
13. CO creates a version tag on the merge commit: `v<MAJOR>.<MINOR>.<PATCH>` (incrementing PATCH). See [BRANCHING.md](BRANCHING.md) Release Tagging section.
14. CO propagates `main` to active epic branches

## DEV Availability

For S1/S2 direct assignment, PO needs to know which DEV is available.

### Single-Agent Context

When there is only one DEV agent, DEV is always "available" and the availability
check is trivially resolved. PO assigns the DEV directly. The key consideration
is **what in-progress work gets interrupted**:

1. PO checks the current sprint plan for the DEV's in-progress ticket
2. PO and SM (via `@sm`) decide whether the in-progress ticket is paused or context-switched
3. SM records the interruption in the sprint plan
4. DEV completes the hotfix before resuming sprint work

### Multi-Agent Context

When multiple DEV agents exist:

1. **Check the current sprint plan** (`.scrum/sprints/SPRINT-<NNN>.md`) to see which
   DEVs are assigned to which tickets and their current status
2. **Prefer DEVs not in mid-implementation** — a DEV whose ticket is `backlog` or
   `done` is less disrupted than one who is `in-progress`
3. **Prefer DEVs with relevant domain knowledge** — if the bug is in module X, prefer
   the DEV who last worked on module X
4. **If no DEV is available without sprint disruption**, PO and SM negotiate which
   in-progress ticket to pause. SM adjusts the sprint plan.
5. **Document the assignment reasoning** in the CR/bug report's Assignment section

### DEV Registry

The sprint plan must document which DEV agents are active for the sprint:

| DEV ID | Specialization/Notes | Current Assignment |
|--------|---------------------|--------------------|
| _DEV-1_ | _e.g., backend, auth module_ | _TICKET-NNN-MM or available_ |

## Hotfix-to-Epic Propagation

When a hotfix is merged to `main`, active epic branches must be updated to include
the fix. This can cause conflicts:

### Standard propagation (no conflicts)

1. CO merges `main` into each active epic branch after integrating the hotfix
2. No action needed from DEV

### Trivial conflicts

1. CO resolves trivial conflicts (whitespace, import ordering, non-semantic)
2. See Merge Conflict Resolution in [ROLES.md](ROLES.md)

### Semantic conflicts

When the hotfix changes code that an active epic branch has also modified:

1. CO identifies the conflict and notifies the DEV working on the affected epic
2. DEV resolves the conflict on the epic branch, ensuring both the hotfix behavior
   and the epic's changes are preserved
3. CO verifies the resolution and completes the merge
4. If the conflict is complex, DEV consults SA to ensure architectural consistency

### Edge case: hotfix to an area under active ticket development

If a hotfix touches code that a DEV is currently working on in a ticket branch:

1. CO merges `main` into the epic branch first
2. DEV merges the updated epic branch into their ticket branch
3. DEV resolves any conflicts in their ticket branch
4. Normal review flow continues

## Workflow Diagram

```
Stakeholder reports issue
        |
        v
   PO analyzes & assigns severity
        |
        +--[S1/S2]--> PO assigns DEV directly
        |                   |
        |              PO notifies CO (@co) --> CO creates hotfix branch
        |              PO notifies SM (@sm)    |
        |                           DEV fixes --> CO reviews
        |                                              |
        |                    +--[S1]--> CO merges to main --> PO verifies post-integration (4h)
        |                    |                                     |
        |                    |                          [fail] --> CO rollback --> DEV re-fixes
        |                    |
        |                    +--[S2]--> PO accepts/rejects pre-integration
        |                                     |
        |                          [accepted] --> CO merges to main
        |                          [rejected] --> DEV re-fixes
        |                                              |
        |                                         CO propagates main to epic branches
        |                                              |
        |                                         SM adjusts sprint
        |
        +--[S3/S4]--> PO hands to SM (@sm) --> SM estimates & schedules
                                              |
                                         SM notifies CO (@co) --> CO creates hotfix branch
                                              |
                                         DEV fixes --> CO reviews --> PO accepts/rejects
                                              |                           |
                                         [accepted] --> CO merges    [rejected] --> DEV re-fixes
                                              |
                                         CO propagates main to epic branches
```

## Branching

Hotfix branches follow a separate naming convention from epic/ticket branches.
All hotfix branches exist in the `game/` submodule; `main` below refers to `game/main`.

- **Branch**: `hotfix/CR-<NNN>` (created from `main` by CO)
- **Merges to**: `main` directly (after CO review)
- **Lifecycle**: Short-lived, typically hours (S1/S2) or days (S3/S4)

## File Organization

```
.scrum/
  cr-bugs/
    CR-001.md          # Individual CR/bug reports
    CR-002.md
  reviews/
    CR-001-review.md   # Hotfix review records
```

## Status Tracking

CR/Bug statuses: `reported` | `analyzing` | `assigned` | `in-progress` | `review` | `accepted` | `rejected` | `resolved`

## Interaction with Sprint Work

- **S1/S2 pulls DEV from sprint**: SM must be notified and adjusts sprint velocity/scope
- **S3/S4 fits into sprint**: SM adds CR/bug as a sprint item, balancing against planned tickets
- If a sprint is overloaded with S3/S4 bugs, SM negotiates with PO on what planned work to defer
- Resolved CR/bugs count toward sprint velocity

## Role Responsibilities in This Workflow

| Role | Responsibility |
|------|---------------|
| **PO** | Analyze issue, assign severity, create CR/bug report, check DEV availability, assign DEV (S1/S2) or hand to SM (S3/S4), **notify CO (`@co`) for S1/S2 hotfix branch**, **accept/reject fix** (post-integration for S1, pre-integration for S2/S3/S4) |
| **SM** | Adjust sprint capacity (S1/S2), estimate and schedule (S3/S4), notify CO (`@co`) for S3/S4 hotfix branch, track impact on sprint |
| **DEV** | Implement fix, write tests, verify fix on hotfix branch, resolve semantic merge conflicts during epic propagation |
| **CO** | Create hotfix branch, review code quality (using review template), integrate to `main` (only after PO acceptance, except S1 immediate integration), **create version tag after integration**, propagate `main` to active epic branches, rollback if S1 post-verification fails |
| **SA** | Consulted if fix involves architectural changes, cross-cutting concerns, or complex propagation conflicts |
