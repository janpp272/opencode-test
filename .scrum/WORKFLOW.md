# Scrum Workflow

## Overview

This project follows a scrum-based development process with 1-week sprints.
All roles collaborate closely and can consult each other at any point.

There are **two workflows**:

1. **Primary workflow** (this document): Epic-based feature development through the full scrum process
2. **Secondary workflow** ([HOTFIX-WORKFLOW.md](HOTFIX-WORKFLOW.md)): CR/bug hotfix process that bypasses epic engineering for urgent or small fixes

## Source Code vs. Process Artifacts

This distinction governs all ownership and commit rules:

- **Source code**: Any file that becomes part of the product — application code, test
  code, configuration files consumed by the application (e.g., `build.gradle.kts`,
  `Dockerfile`, CI/CD pipelines), scripts, assets, documentation shipped with the
  product. All source code lives in the `game/` submodule. **CI/CD pipelines are
  source code** — DEV authors them, CO reviews them during code review like any other
  source code.
- **Repo configuration**: Files that govern the repository and development tooling but
  are not part of the product — `.gitignore` (in both repos), `.gitmodules`, linting
  configs, editor configs, pre-commit hooks. Owned by CO.
- **Scrum artifacts**: Everything inside `.scrum/` (in the outer `eng/` repo). Governed
  by role-specific ownership rules (see [BOUNDARIES.md](BOUNDARIES.md)).

### Repository Structure

The project uses **git submodules** to separate process artifacts from source code:

- **Outer repo (`eng/`)**: Scrum framework, agent configs, knowledge base — always on
  `main`, no code branching. All `[scrum]` commits go here.
- **Inner repo (`game/`)**: Git submodule containing all source code — this is where
  `epic/*`, `ticket/*`, and `hotfix/*` branching happens.

This ensures scrum artifacts are always visible regardless of which code branch an
agent is working on. See [BRANCHING.md](BRANCHING.md) for full details.

When in doubt: if a file affects what gets built, shipped, or tested, it is source code
and belongs in `game/`.

## Roles

| Role | Abbreviation | Primary Responsibility |
|------|-------------|----------------------|
| Product Owner | PO | Translates stakeholder requests into epics and requirements |
| Scrum Master | SM | Refines epics into tickets, estimates, and manages sprints |
| Developer | DEV | Implements tickets, writes tests, submits changes |
| Code Owner | CO | Manages branches, integrates code, maintains quality |
| Software Architect | SA | Owns architecture, ensures modularity and quality |

**Each role has strict boundaries.** See [BOUNDARIES.md](BOUNDARIES.md) for what
each role owns and what each role must never do.

### Role Sharing

In smaller teams, one person may wear multiple hats. See the Role Sharing section
in [ROLES.md](ROLES.md) for rules on how this works without violating boundaries.

## Notification Mechanism

Throughout this workflow, roles are required to "notify" each other at specific
handoff points. In an AI-agent context (OpenCode), notification works as follows:

1. **Primary method**: Use `@<role>` mentions (e.g., `@sm`, `@co`, `@sa`, `@dev`) to
   invoke the target role's agent. This is the standard way to hand off work or
   request action.
2. **Artifact-based handoff**: In addition to the `@` mention, update the relevant
   artifact's status field to signal the transition. The combination of status change
   + `@` mention constitutes a complete notification.
3. **Stakeholder notification**: When a role needs stakeholder input (escalation,
   acceptance, clarification), the role addresses the user directly in the
   conversation without an `@` prefix.
4. **Notification is synchronous in AI context**: When one agent `@` mentions another,
   the invoked agent acts immediately. There is no asynchronous queue. The invoking
   agent waits for the response before proceeding.

**All workflow steps that say "notify" or "hand to" mean**: update the artifact
status + invoke the target role via `@<role>` mention with the artifact reference.

## Bootstrap Procedure (First-Time Setup)

Before the normal workflow stages can run, the repository must be initialized.
This happens exactly once, when the project is brand new.

### Prerequisites

- The outer git repository (`eng/`) exists with `.scrum/` framework documents
- The inner git repository (`game/`) exists as a submodule of `eng/`

### Bootstrap Steps

1. **CO** initializes both repositories — outer (`eng/`) and inner (`game/` submodule)
2. **CO** commits repo configuration in both repos (`.gitignore`, linting configs, editor
   configs) using the `[config][CO]` prefix
3. **SA** creates the initial architecture ADR (`ADR-001`) defining the foundational
   technology choices, project structure, and module boundaries. This is committed
   via `[scrum][SA]` to the outer repo
4. **All roles** commit the `.scrum/` framework documents (templates, workflow docs)
   to the outer repo's `main` using `[scrum][<ROLE>]` prefixes for their respective artifacts
5. **CO** verifies `main` is in a clean state in both repos
6. Normal workflow begins at Stage 1

### Bootstrap in Single-Agent Context

When a single agent performs all roles, the bootstrap collapses to:

1. Initialize both repositories (outer + submodule)
2. Commit all `.scrum/` framework documents: `[scrum][CO]` (since CO owns repo setup)
3. Commit repo configuration in both repos: `[config][CO]`
4. Create the foundational ADR: `[scrum][SA]`
5. Proceed to Stage 1

The key constraint remains: **no source code is committed during bootstrap**. The
first source code commit happens on a ticket branch in `game/` during Stage 5, after
at least one epic and ticket exist.

---

## Workflow Stages

### Stage 1: Stakeholder Request (Input)

The stakeholder (you) provides a request or idea. This is the raw input.

### Stage 2: Epic Creation (PO)

> **Ownership**: Epics and requirements belong exclusively to PO. No other role may modify them.

1. PO receives the stakeholder request
2. PO creates an epic in `.scrum/epics/EPIC-<NNN>.md` using the epic template
3. PO writes structured, prioritized, testable requirements for the epic
4. PO identifies cross-epic dependencies (see epic template Dependencies section)
5. PO may consult SA for feasibility and architectural fit
6. PO hands the epic to SM for refinement

### Stage 3: Refinement & Ticketing (SM)

> **Ownership**: Tickets, backlog, and sprint plans belong exclusively to SM. No other role may create, modify, or reorder them.

1. SM receives the epic from PO
2. SM verifies the epic's SA Consultation Record is filled in (if the epic introduces a new domain, integration, or capability, SA must have been consulted before SM proceeds)
3. SM breaks the epic into implementable tickets
4. For each ticket, SM creates `.scrum/tickets/EPIC-<NNN>/TICKET-<NNN>-<MM>.md`
5. SM writes ticket description, acceptance criteria, and story point estimate
6. SM may consult SA for technical feasibility and DEV for effort sanity-check
7. SM assigns tickets to sprints in `.scrum/sprints/SPRINT-<PI>-<SEQ>.md` (see [PI-FRAMEWORK.md](PI-FRAMEWORK.md) Sprint Naming Convention)
8. SM notifies CO to create the epic branch

### Stage 4: Branch Setup (CO)

> **Ownership**: All branch operations (creation, merging, deletion) and `main` integrity belong exclusively to CO.

1. CO creates an epic branch in the `game/` submodule: `epic/EPIC-<NNN>` from `main`
2. Developers will create feature branches from the epic branch for each ticket

### Stage 5: Implementation (DEV)

> **Ownership**: Source code belongs exclusively to DEV. No other role (PO, SM, CO, SA) may modify source code for any reason.

1. DEV picks up an assigned ticket
2. DEV reads relevant sections of [KNOWLEDGE.md](KNOWLEDGE.md) and learnings from related past tickets
3. DEV creates a feature branch in `game/`: `ticket/EPIC-<NNN>-<MM>` from `epic/EPIC-<NNN>`
4. DEV implements the ticket requirements (working in `game/`)
5. DEV commits code changes in `game/` with the `[TICKET-<NNN>-<MM>]` prefix (see [BRANCHING.md](BRANCHING.md) commit conventions)
6. DEV writes tests and verifies their own code:
   - Run `./gradlew check` from `game/` — all tests must pass
   - Run the application (`./gradlew run` or `java -jar` the fat JAR) to verify runtime behavior. Structural/reflective tests alone are insufficient — they cannot catch missing assets, runtime exceptions, or incorrect visual behavior. DEV must confirm the application launches and the ticket's acceptance criteria are observably met.
7. DEV fills in the ticket's Learnings section and commits to the outer repo with `[scrum][DEV]` prefix
8. DEV updates the ticket status to `review`
9. DEV notifies CO that the feature branch is ready for review, confirming that all tests pass and the application runs correctly
10. DEV may consult SA for architectural questions during implementation

**Note on re-estimation**: If during implementation DEV discovers the ticket is
significantly larger than estimated, DEV notifies SM. SM may re-estimate, split the
ticket, or adjust the sprint. See [ROLES.md](ROLES.md) SM responsibilities.

**Re-estimation threshold**: A ticket requires re-estimation when DEV believes the
actual effort will exceed the original estimate by **50% or more** (e.g., a 2-point
ticket that will take 3+ points of effort, or a 5-point ticket that will take 8+).
DEV must notify SM as soon as this becomes apparent — do not wait until the ticket
is nearly complete.

### Stage 6: Code Review (CO)

> **Ownership**: CO reviews code quality on feature branches. CO never modifies source code — issues are sent back to DEV.

1. CO reviews submitted changes on the **feature branch** (not yet merged to epic branch)
2. CO **runs all tests** on the feature branch before beginning the review:
   - Run `./gradlew check` from `game/` — all tests must pass. If tests fail, CO sends the branch back to DEV immediately without proceeding to the review checklist.
3. CO checks for:
   - Code cleanliness and consistency
   - Adherence to project conventions
   - No missing files, imports, or dead code
   - Proper test coverage exists (not functional correctness — that's DEV's job)
   - **Asset path verification**: Every `loadTexture()`, `loadModel()`, or `loadAsset()` call references an asset that is either bundled in the project or available via a declared dependency in `build.gradle.kts` (see KL-012)
   - **Learnings verification**: DEV has filled in the ticket's Learnings section (not blank or template-only)
   - **SA consultation verification**: If the ticket touches multiple modules or introduces new patterns/libraries, the SA Consultation Record in the ticket must be filled in. If it's blank and the change warrants consultation, CO sends the ticket back to DEV to consult SA first.
4. CO creates a review document in `.scrum/reviews/` — **one review document per ticket branch** (file naming: `TICKET-NNN-MM-review.md`)
5. If changes are needed, CO sends feedback to DEV; DEV fixes on the feature branch; repeat
6. Once approved, **CO merges the feature branch into the epic branch**
7. CO fills in the review document's Learnings section

### Stage 7: PO Acceptance (PO)

> **Ownership**: PO validates completed work against original requirements. PO is the final authority on whether work meets the stakeholder's needs.

1. When all tickets for an epic are merged to the epic branch and reviewed by CO, CO notifies PO that the epic is ready for acceptance
2. PO validates the implementation against the epic's requirements:
   - All Must Have (P1) requirements are satisfied
   - Should Have (P2) requirements are satisfied or explicitly deferred with justification
   - Acceptance criteria from tickets are met
3. PO marks the epic as `accepted` or `rejected`

**If accepted**:
- PO notifies CO that the epic is ready for integration to `main`
- Proceed to Stage 8

**If rejected**:
- PO documents what is missing or wrong in the epic, referencing specific requirements
- PO notifies SM with the rejection details
- SM creates new tickets or reopens existing ones to address the gaps
- Work re-enters Stage 5 for the new/reopened tickets
- The rejection cycle repeats Stages 5-7 until PO accepts

### Stage 8: Integration (CO)

> **Ownership**: CO integrates accepted epic branches into `main`.

1. CO integrates the epic branch into `game/main` using a `[merge]` commit
2. CO verifies `game/main` is in a clean state after integration:
   - Run `./gradlew check` from `game/` — all tests must pass
   - Run the application (`./gradlew run` or `java -jar` the fat JAR) to verify it launches without errors. If the application crashes or tests fail, CO does **not** proceed — see Rollback Process below.
3. CO creates a version tag on the merge commit (see [BRANCHING.md](BRANCHING.md) Release Tagging section)
4. CO deletes the epic branch in `game/`
5. CO propagates `game/main` changes to any other active epic branches to keep them current
6. CO updates the submodule pointer in the outer repo (`eng/`):
   ```bash
   cd /path/to/eng
   git add game
   git commit -m "[config][CO] Update game submodule to latest main (EPIC-NNN integrated)"
   ```

**If integration breaks `game/main`** — see Rollback Process below.

### Stage 9: Architecture Oversight (SA — continuous)

> **Ownership**: Architecture decisions and ADRs belong exclusively to SA. SA advises and defines structure — SA never modifies code, tickets, or requirements directly.

SA operates continuously, not just at a single stage. SA's concrete review triggers:

- **At epic creation**: PO must consult SA before finalizing any epic that introduces a new domain, external integration, or capability
- **At refinement**: SM must consult SA when tickets touch multiple modules or introduce new patterns
- **During implementation**: DEV must consult SA before introducing new libraries, patterns, or structural changes
- **Before integration**: CO must consult SA before integrating an epic that changes project structure
- **On demand**: SA can flag architectural risks at any stage and request review

SA maintains `.scrum/architecture/` with decision records and diagrams.

## Rollback Process

If `game/main` is broken after integration (tests fail, critical bug introduced):

1. CO immediately reverts the merge commit on `game/main` using `[rollback] Revert EPIC-<NNN>: <reason>`
2. CO updates the submodule pointer in the outer repo to reflect the rollback
3. CO notifies SM and PO of the rollback
4. SM creates a new ticket to investigate and fix the issue
5. The fix follows the normal Stage 5-8 flow (DEV fixes, CO reviews, PO accepts, CO integrates)
6. SA is consulted if the breakage suggests an architectural problem

CO is authorized to revert merge commits on `game/main` without waiting for approval
from other roles. Speed is critical — a broken `main` blocks everyone.

## Mid-Sprint Scope Changes

### Adding work mid-sprint

1. PO communicates the change to SM with justification
2. SM assesses impact on current sprint capacity
3. SM and PO negotiate what planned work to defer if capacity is exceeded
4. SM updates the sprint plan and notifies affected DEVs
5. New tickets follow normal Stages 3-8

### Epic cancellation

1. PO marks the epic status as `cancelled` with a reason
2. SM marks all unstarted tickets as `cancelled`
3. In-progress tickets: SM and PO decide whether to complete, abandon, or salvage
4. CO cleans up the epic branch (delete if no useful work; merge salvageable work if PO accepts)
5. All roles record learnings in the relevant artifacts

## Sprint Cadence

- **Duration**: 1 week
- **Estimation**: Story Points (Fibonacci: 1, 2, 3, 5, 8, 13)
- **Ceremonies**:
  - Sprint Planning: beginning of sprint (SM leads, all attend)
  - Sprint Review: end of sprint (SM leads, review completed work)
  - Retrospective: end of sprint (identify improvements, review and promote learnings)

## Stage SLAs and Timeout Detection

Each workflow stage has an expected turnaround time. SM monitors these and
escalates when a stage exceeds its SLA.

| Stage | Role | SLA | Escalation |
|-------|------|-----|------------|
| Epic Creation (Stage 2) | PO | 1 business day from stakeholder request | SM prompts PO |
| Refinement (Stage 3) | SM | 1 business day from epic handoff | PO follows up with SM |
| Branch Setup (Stage 4) | CO | 2 hours from SM request | SM follows up with CO |
| Implementation (Stage 5) | DEV | Per ticket estimate (1-3 days typical) | SM checks daily, flags if exceeding estimate by 50%+ |
| Code Review (Stage 6) | CO | 4 hours for tickets, 1 hour for S1/S2 hotfixes | SM follows up with CO |
| PO Acceptance (Stage 7) | PO | 4 hours for epic acceptance | SM prompts PO |
| Integration (Stage 8) | CO | 2 hours from PO acceptance | SM follows up with CO |

**SM responsibility**: SM tracks stage timestamps in the sprint plan. When a stage
exceeds its SLA, SM notifies the responsible role. If the role does not respond
within a reasonable time, SM escalates to the stakeholder.

**In AI-agent context**: SLAs are measured in conversation turns / active work time
rather than wall-clock time. The intent is to ensure no stage is silently stalled,
not to enforce strict time limits on agents that work synchronously.

## Multi-Sprint Epics

Epics may span multiple sprints. When an epic's tickets don't all fit in a single
sprint, the following rules apply:

1. **SM splits tickets across sprints** based on dependencies and priority. Tickets
   that must complete first (dependencies) go in earlier sprints.
2. **The epic branch stays open** across sprints. CO keeps it synced with `main`
   (merging `main` into the epic branch) at the start of each new sprint.
3. **PO acceptance (Stage 7) happens once** when all tickets are complete and merged
   to the epic branch, not per-sprint. Individual ticket reviews by CO (Stage 6)
   happen as each ticket is completed.
4. **Sprint reviews cover completed tickets**, not the whole epic. SM tracks which
   epic tickets were done in each sprint.
5. **Risk mitigation**: For epics spanning 3+ sprints, PO and SM should review
   progress at each sprint boundary and evaluate whether the remaining scope is still
   viable. PO may adjust requirements or descope if the epic is growing beyond its
   original business value.
6. **Epic branch health**: Long-lived epic branches accumulate merge risk. CO must
   sync from `main` at least once per sprint, and SM should prioritize finishing
   in-progress epics over starting new ones to keep branch lifetimes short.

## Knowledge Sharing

All roles record learnings in their artifacts and promote cross-cutting insights to
the shared [KNOWLEDGE.md](KNOWLEDGE.md). See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md)
for the full process.

- **Ticket-level**: Learnings recorded in the artifact itself (ticket, epic, CR/bug, review, sprint, ADR)
- **Cross-cutting**: Promoted to KNOWLEDGE.md when they apply beyond a single artifact
- **Before starting work**: Read relevant KNOWLEDGE.md sections and past ticket learnings
- **At sprint retro**: SM reviews all ticket-level learnings and facilitates promotion

## Status Tracking

Ticket statuses: `backlog` | `ready` | `in-progress` | `review` | `done`
Epic statuses: `draft` | `refined` | `in-progress` | `review` | `accepted` | `rejected` | `done` | `cancelled`
Sprint statuses: `planning` | `active` | `completed`
CR/Bug statuses: `reported` | `analyzing` | `assigned` | `in-progress` | `review` | `accepted` | `rejected` | `resolved`
Review statuses: `pending` | `approved` | `changes-requested`
ADR statuses: `proposed` | `accepted` | `deprecated` | `superseded`

### Valid Status Transitions

Only the transitions listed below are permitted. Any unlisted transition is invalid.
The role in parentheses is the one responsible for making the transition.

**Ticket**:
```
backlog --(SM)--> ready --(DEV)--> in-progress --(DEV)--> review --(CO)--> done
                                       ^                    |
                                       +-----(CO: changes requested)
```
- `backlog` -> `ready`: SM assigns ticket to a sprint
- `ready` -> `in-progress`: DEV picks up the ticket
- `in-progress` -> `review`: DEV completes implementation and notifies CO
- `review` -> `in-progress`: CO requests changes (DEV re-works)
- `review` -> `done`: CO approves and merges feature branch to epic branch

**Epic**:
```
draft --(PO)--> refined --(SM/CO)--> in-progress --(CO)--> review --(PO)--> accepted --(CO)--> done
                                                              |                                   ^
                                                              +--(PO: rejected)--> rejected ------+
                                                                                  (DEV re-works,
                                                                                   re-enters review)
```
- `draft` -> `refined`: PO finalizes requirements, hands to SM
- `refined` -> `in-progress`: SM creates tickets, CO creates epic branch
- `in-progress` -> `review`: All tickets are done and merged to epic branch
- `review` -> `accepted`: PO accepts the epic
- `review` -> `rejected`: PO rejects the epic (missing requirements)
- `rejected` -> `review`: DEV addresses gaps, work re-enters review
- `accepted` -> `done`: CO integrates epic branch to `main`
- Any status -> `cancelled`: PO cancels the epic (with reason)

**Sprint**:
```
planning --(SM)--> active --(SM)--> completed
```

**CR/Bug**:
```
reported --(PO)--> analyzing --(PO)--> assigned --(DEV)--> in-progress --(DEV)--> review
    |                                                                                |
    +--[S1/S2: PO assigns directly]----->---->----->----->----->----->----->----+      |
                                                                                     v
                                                                              (CO reviews)
                                                                                     |
                                                              +--accepted --(CO)--> resolved
                                                              |      ^
                                                    (PO)------+      |
                                                              |      +---- (re-review after fix)
                                                              +--rejected --(DEV re-fixes)--> review
```
- `reported` -> `analyzing`: PO begins analysis
- `analyzing` -> `assigned`: PO assigns severity and routes (S1/S2 direct to DEV, S3/S4 via SM)
- `assigned` -> `in-progress`: DEV begins work
- `in-progress` -> `review`: DEV completes fix
- `review` -> `accepted`: PO accepts the fix
- `review` -> `rejected`: PO rejects the fix
- `rejected` -> `review`: DEV addresses feedback, re-submits
- `accepted` -> `resolved`: CO integrates to `main`

**Review**:
```
pending --(CO)--> approved
pending --(CO)--> changes-requested --(DEV fixes, CO re-reviews)--> pending
```

**ADR**:
```
proposed --(SA)--> accepted --(SA)--> deprecated
proposed --(SA)--> accepted --(SA)--> superseded (by newer ADR)
```

## File Organization

```
eng/                               # Outer repo (always on main)
  .gitmodules                      # Git submodule registration
  .gitignore                       # Outer repo gitignore
  opencode.json                    # Agent configuration
  .opencode/
    agents/
      po.md                        # Agent prompts
      sm.md
      dev.md
      co.md
      sa.md
  .scrum/
    WORKFLOW.md                    # This file
    ROLES.md                       # Role definitions and responsibilities
    BRANCHING.md                   # Git branching strategy
    CONSULTATION.md                # Inter-role consultation guidelines
    BOUNDARIES.md                  # Role boundaries and ownership rules
    KNOWLEDGE-SHARING.md           # Knowledge sharing process
    KNOWLEDGE.md                   # Shared team knowledge base
    HOTFIX-WORKFLOW.md             # CR/bug secondary workflow
    PI-FRAMEWORK.md                # Product Increment framework
    STAKEHOLDER-REQUESTS.md        # Stakeholder request log
    epics/
      EPIC-001.md                  # Epic documents
    tickets/
      EPIC-001/
        TICKET-001-01.md           # Tickets for epic 001
        TICKET-001-02.md
    sprints/
      SPRINT-001-01.md              # Sprint planning and tracking
    templates/
      epic.md                      # Epic template (PO uses this)
      ticket.md                    # Ticket template (SM uses this)
      sprint.md                    # Sprint template (SM uses this)
      review.md                    # Code review template (CO uses this)
      cr-bug.md                    # CR/Bug report template (PO uses this)
      adr.md                       # Architecture Decision Record (SA uses this)
      pi.md                        # Product Increment template (PO uses this)
    architecture/
      DECISIONS.md                 # Architecture decision log
      ADR-001.md                   # Individual decision records
    cr-bugs/
      CR-001.md                    # CR/bug reports (secondary workflow)
    reviews/
      TICKET-001-01-review.md      # Code review records (per ticket branch)
      CR-001-review.md             # Code review records (hotfix reviews)
    pis/
      PI-OVERVIEW.md               # PI index
      PI-001.md                    # Individual PI documents
  game/                            # Inner repo (git submodule — code branching here)
    .gitignore                     # Game-specific gitignore
    build.gradle.kts               # Build configuration
    settings.gradle.kts
    gradlew / gradlew.bat
    gradle/
    src/
      main/java/                   # Application source code
      test/java/                   # Unit tests
      componentTest/java/          # Component tests
      integrationTest/java/        # Integration tests
```
