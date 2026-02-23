# Git Branching Strategy

## Repository Structure

This project uses a **two-repository** structure with git submodules:

```
eng/                    # Outer repo — scrum framework, agent configs, knowledge base
├── .scrum/             # All scrum artifacts (always visible, always on main)
├── .opencode/          # Agent configurations
├── opencode.json       # OpenCode root config
├── .gitmodules         # Submodule registration
└── game/               # Inner repo (git submodule) — ALL source code
    ├── src/
    ├── build.gradle.kts
    └── ...
```

### Why Two Repos?

Scrum artifacts (`.scrum/`) are committed directly to `main`. In a single-repo setup,
these commits are invisible on `epic/*` and `ticket/*` branches created before those
commits. This caused sprint plans, tickets, and knowledge base entries to be missing
from developers' working trees. See KL-002 in [KNOWLEDGE.md](KNOWLEDGE.md).

The submodule approach solves this: `.scrum/` lives in the outer repo which is **always
on `main`**. Code branches exist only in the inner repo (`game/`). Agents always see
the latest scrum artifacts regardless of which code branch they are working on.

### Cloning

```bash
git clone --recursive <eng-remote-url>
```

This clones the outer repo and the `game/` submodule in a single command.

## Source Code vs. Other Files

See [WORKFLOW.md](WORKFLOW.md) and [ROLES.md](ROLES.md) for the full definition. Summary:

- **Source code**: Everything inside `game/` that becomes part of the product (application
  code, tests, build files, CI/CD). Only DEV may commit source code. All source code
  lives in the `game/` submodule.
- **Repo configuration**: `.gitignore` (in both repos), `.gitmodules`, linting/editor
  configs, pre-commit hooks. Only CO may modify, using `[config][CO]` prefix.
- **Scrum artifacts**: Everything inside `.scrum/` (in the outer repo). Role-specific
  ownership, committed directly to `main` using `[scrum][ROLE]` prefix.

## Initial Repository Setup

Before any branches exist, the repository must be bootstrapped. See the Bootstrap
Procedure in [WORKFLOW.md](WORKFLOW.md) for the full steps. In short:

1. CO creates both repositories (outer `eng/` and inner `game/` submodule)
2. CO commits repo configuration in both repos (`[config][CO]`)
3. SA creates the foundational ADR (`[scrum][SA]`)
4. All roles commit their `.scrum/` artifacts to `main` in the outer repo
5. No source code exists yet — the first code commit happens on a ticket branch in `game/`

## Branch Types

### Outer Repo (`eng/`) — No Code Branching

The outer repo is **always on `main`**. It has no epic, ticket, or hotfix branches.
All roles commit their scrum artifacts directly to `main` here. CO commits repo
configuration changes here.

### Inner Repo (`game/`) — All Code Branching

All code branches are created and managed in the `game/` submodule:

#### `main` (in `game/`)

- The single source of truth for source code
- Always in a releasable state
- Only CO merges **code branches** into `main` (epic and hotfix branches)
- Direct commits of source code to `main` are **never allowed**

#### `epic/EPIC-<NNN>` (in `game/`)

- Created by CO from `main` when an epic enters development
- One epic branch per epic
- Feature branches are merged into this branch by **CO** after review approval
- CO integrates into `main` once the epic is fully complete, reviewed, and accepted by PO
- Deleted after successful integration

#### `ticket/EPIC-<NNN>-<MM>` (in `game/`)

- Created by DEV from the epic branch
- One branch per ticket
- DEV works on this branch; CO merges it into the epic branch after review approval
- Deleted after merge into epic branch

#### `hotfix/CR-<NNN>` (in `game/`)

- Created by CO from `main` for CR/bug fixes (secondary workflow)
- One branch per CR/bug report
- DEV implements the fix on this branch
- CO reviews and merges directly into `main`
- Deleted after integration
- See [HOTFIX-WORKFLOW.md](HOTFIX-WORKFLOW.md) for the full process

## Branch Lifecycle

All code branches exist in the `game/` submodule:

```
game/ main
  |
  +-- epic/EPIC-001                  (CO creates)
  |     |
  |     +-- ticket/EPIC-001-01      (DEV creates, works on it)
  |     |     +-- CO reviews, CO merges into epic branch
  |     +-- ticket/EPIC-001-02      (DEV creates, works on it)
  |     |     +-- CO reviews, CO merges into epic branch
  |     +-- ticket/EPIC-001-03      (DEV creates, works on it)
  |     |     +-- CO reviews, CO merges into epic branch
  |     |
  |     +-- [all tickets done + reviewed, PO accepts, CO merges to main]
  |     +-- [CO updates submodule pointer in outer repo]
  |
  +-- hotfix/CR-001                  (CO creates from main for CR/bug)
  |     |
  |     +-- [DEV fixes, CO reviews, CO merges to main]
  |     +-- [CO updates submodule pointer in outer repo]
  |
  +-- epic/EPIC-002                  (next epic)
        ...
```

## Rules

### Code Branching Rules (in `game/`)

1. **CO** is the only role that creates epic/hotfix branches and merges code into `game/main`
2. **CO** merges feature branches into epic branches after review approval
3. **DEV** creates ticket branches from the epic branch and works on them
4. No source code commits on `game/main` — ever
5. No direct work on epic branches — always use ticket branches
6. Epic branches are integrated to `game/main` only when **all** tickets are complete, reviewed by CO, and accepted by PO
7. Keep branches short-lived: tickets should be 1-3 days of work
8. If `game/main` advances while an epic is in progress, CO rebases/merges `main` into the epic branch to keep it current

### Scrum and Config Commit Rules (in `eng/`)

9. **`.scrum/` commits**: All roles commit their own scrum artifacts directly to the outer repo's `main` using the `[scrum]` prefix. These commits must **never** touch source code files.
10. **Repo config commits**: CO commits repo configuration changes directly to `main` (in either repo as appropriate) using the `[config][CO]` prefix.

### Submodule Pointer Sync

11. **After every merge to `game/main`** (epic merge, hotfix merge, rollback), CO must update the submodule pointer in the outer repo:
    ```bash
    cd /home/jannik/eng
    git add game
    git commit -m "[config][CO] Update game submodule to latest main (<context>)"
    ```
    This is non-optional. If the submodule pointer is not updated, `git clone --recursive` will check out a stale version of `game/`.

## Naming Convention

| Branch | Pattern | Example |
|--------|---------|---------|
| Main | `main` | `main` |
| Epic | `epic/EPIC-<NNN>` | `epic/EPIC-001` |
| Ticket | `ticket/EPIC-<NNN>-<MM>` | `ticket/EPIC-001-03` |
| Hotfix | `hotfix/CR-<NNN>` | `hotfix/CR-001` |

## Merge Strategy

- **Ticket -> Epic**: CO merge commit after review approval (preserves ticket history)
- **Epic -> Main**: CO merge commit with summary of epic changes (after PO acceptance)
- **Main -> Epic** (sync): CO merge commit (keep epic branch up to date)
- **Hotfix -> Main**: CO merge commit (CR/bug fixes bypass epic flow)

---

## Commit Conventions

### Traceability Chain

Every piece of work must be traceable back to the stakeholder request:

```
Stakeholder Request --> Epic (EPIC-NNN) --> Ticket (TICKET-NNN-MM) --> Commit
```

- Every commit references its ticket (or CR/bug)
- Every ticket references its epic and the requirements it addresses
- Every epic references the original stakeholder request

### Commit Types

There are five types of commits, distinguished by prefix and target repo:

| Type | Prefix | Who May Commit | Which Repo | Which Branch | Contains |
|------|--------|---------------|-----------|-------------|----------|
| **Code** | `[TICKET-NNN-MM]` or `[CR-NNN]` | DEV only | `game/` | Ticket/hotfix branches | Source code and test changes |
| **Scrum** | `[scrum][ROLE]` | Any role (own artifacts) | `eng/` | `main` | `.scrum/` files only |
| **Config** | `[config][CO]` | CO only | `eng/` or `game/` | `main` | Repo config (`.gitignore`, `.gitmodules`, build config) |
| **Merge/Rollback** | `[merge]` or `[rollback]` | CO only | `game/` | `main` | Branch integration or revert |
| **Submodule Update** | `[config][CO]` | CO only | `eng/` | `main` | Updated submodule pointer after merges in `game/` |

### Code Commit Format (DEV only — in `game/`)

DEV is the **only role** that may make code commits. All code commits go on ticket
or hotfix branches in the `game/` submodule, **never** directly on `main` or epic branches.
DEV must be in the `game/` directory when making code commits.

```
[TICKET-NNN-MM] <concise description of what changed and why>
```

Examples:
```
[TICKET-001-03] Add input validation for user registration form
[TICKET-001-03] Fix edge case where empty email passes validation
[TICKET-002-01] Implement event bus for module communication
[CR-005] Fix null pointer in payment callback handler
```

Rules for code commits:
- **Always prefix with the ticket or CR reference** — no exceptions
- **Describe what changed and why**, not just what files were touched
- **One logical change per commit** — don't bundle unrelated changes
- **Never include `.scrum/` file changes in a code commit** — these are separate commits
- If a commit addresses multiple tickets (rare, should be avoided), list all: `[TICKET-001-02][TICKET-001-03] ...`

### Scrum Commit Format (any role — in `eng/`)

All roles commit their own scrum artifacts (epics, tickets, sprints, learnings,
reviews, ADRs, knowledge base entries) directly to `main` in the **outer repo** (`eng/`).
These commits must **only** touch files inside `.scrum/` and **never** touch source code
or repo config. Agents must be in the `eng/` directory (not `game/`) when making
scrum commits.

```
[scrum][<ROLE>] <description referencing the artifact>
```

Examples:
```
[scrum][PO] Create EPIC-003: User notification system
[scrum][PO] Update EPIC-003 requirements after SA feasibility review
[scrum][SM] Create tickets for EPIC-003 (TICKET-003-01 through TICKET-003-05)
[scrum][SM] Update SPRINT-002-01 with EPIC-003 tickets
[scrum][DEV] Record learnings for TICKET-001-03
[scrum][DEV] Update TICKET-001-03 status to review
[scrum][CO] Create review for EPIC-001
[scrum][SA] Create ADR-002: Event-driven module communication
[scrum][SM] Promote learning to KNOWLEDGE.md from SPRINT-001-03 retro
```

Rules for scrum commits:
- **Always prefix with `[scrum][ROLE]`** — this makes them instantly distinguishable from code commits
- **Reference the artifact** being created or modified (epic, ticket, sprint, CR, ADR)
- **Only modify files in `.scrum/`** — if a scrum commit touches source code, it is a violation
- **Each role commits only their own artifacts** — PO commits epics, SM commits tickets/sprints, DEV commits ticket status/learnings, CO commits reviews, SA commits ADRs (see [BOUNDARIES.md](BOUNDARIES.md))

### Config Commit Format (CO only)

CO commits repo configuration changes directly to `main`. These commits must only
touch repo configuration files (`.gitignore`, linting configs, editor configs, etc.)
and never touch source code or `.scrum/` files.

```
[config][CO] <description of configuration change>
```

Examples:
```
[config][CO] Update .gitignore to exclude build artifacts
[config][CO] Add eslint rule for consistent import ordering
[config][CO] Configure pre-commit hook for linting
```

### Merge & Rollback Commit Format (CO only)

CO writes merge commit messages when integrating branches, and rollback messages
when reverting broken integrations:

```
[merge] EPIC-NNN: <epic title> (tickets: TICKET-NNN-01 through TICKET-NNN-XX)
[merge] CR-NNN: <CR/bug title>
[rollback] Revert EPIC-NNN: <reason for rollback>
[rollback] Revert CR-NNN: <reason for rollback>
```

Examples:
```
[merge] EPIC-001: User authentication system (tickets: TICKET-001-01 through TICKET-001-05)
[merge] CR-003: Fix null payment callback
[rollback] Revert EPIC-002: Integration broke payment module tests
```

### Concurrent Scrum Commits

Multiple roles may commit `.scrum/` changes to the outer repo's `main` concurrently,
which can cause push conflicts. To handle this:

1. **Always pull before committing** — `git pull --rebase` before pushing scrum commits
2. **Keep scrum commits small and focused** — one artifact per commit to minimize conflict surface
3. **Scrum commits never conflict with code** — scrum artifacts live in the outer repo,
   code lives in the inner repo (`game/`). They are completely separate git histories
   and can never conflict with each other.
4. **If a push is rejected**, pull with rebase and retry. Scrum file conflicts (rare,
   since each role owns different files) should be resolved by the committing role.

### Shared Artifact Conflict Resolution

Some artifacts are modified by multiple roles (e.g., CR/bug reports are touched by PO,
SM, and DEV in different sections). When a scrum commit conflict occurs in a shared
artifact:

1. **The role committing second** pulls with rebase and resolves the conflict
2. **Only modify your own sections** — if the conflict is in another role's section, the
   resolving role must preserve the other role's content exactly. When in doubt, consult
   the other role before resolving.
3. **Section ownership in shared artifacts**:
   - CR/bug reports: PO owns analysis/severity/acceptance fields; SM owns scheduling/estimate
     fields; DEV owns resolution/learnings fields
   - Tickets: SM owns all content; DEV may only update status and learnings fields
   - KNOWLEDGE.md: each role owns their designated section
4. **If a conflict cannot be resolved without modifying another role's section**, the
   resolving role notifies (via `@<role>`) the section owner and waits for them to
   commit first, then rebases on top.

### Commit Permissions Summary

| Role | Code commits | Scrum commits | Config commits | Merge/Rollback commits | Which Repo |
|------|-------------|--------------|---------------|----------------------|------------|
| **DEV** | Yes | Own ticket status + learnings only | No | No | `game/` (code), `eng/` (scrum) |
| **PO** | **Never** | Epics, CR/bug reports | No | No | `eng/` only (`.scrum/`) |
| **SM** | **Never** | Tickets, sprints, knowledge | No | No | `eng/` only (`.scrum/`) |
| **CO** | **Never** | Reviews | Yes | Yes | Both repos |
| **SA** | **Never** | ADRs, architecture docs | No | No | `eng/` only (`.scrum/`) |

### Working Directory Reference

| Action | Working Directory | Command Context |
|--------|------------------|----------------|
| Code implementation | `game/` | `cd game/` — all `git checkout`, `git commit`, `./gradlew` |
| Scrum artifact commits | `eng/` | `cd` to `eng/` root — `git add .scrum/...`, `git commit` |
| Branch operations | `game/` | CO creates/merges branches in `game/` |
| Submodule pointer update | `eng/` | CO runs `git add game && git commit` after merges in `game/` |
| Running tests | `game/` | `cd game && ./gradlew check` |

---

## Release Tagging

Version tags are created in the `game/` submodule to mark release points. See
[ADR-003](architecture/ADR-003.md) for the full rationale.

### Tag Format

- **Format**: `v<MAJOR>.<MINOR>.<PATCH>` (e.g., `v0.1.0`, `v0.2.0`, `v0.2.1`)
- **Annotated tags** (not lightweight) — includes tagger, date, and message
- Tags exist **only in `game/`** — the `eng/` outer repo does not get version tags

### Version Components

| Component | Increments When | Who Decides |
|-----------|----------------|-------------|
| **MAJOR** | Game generation milestone (prototype → alpha, alpha → beta, etc.) | PO |
| **MINOR** | Program Increment (PI) completion | Automatic (PI number = MINOR) |
| **PATCH** | Hotfix integrated to `main` | Automatic (resets to 0 on next PI) |

### When CO Creates Tags

1. **After PI integration** (Stage 8): CO creates a tag on the epic-to-main merge commit.
   Tag message: `PI-<NNN> completion`
2. **After hotfix integration**: CO creates a tag on the hotfix-to-main merge commit.
   Tag message: `CR-<NNN> hotfix: <brief description>`

### Tag Creation Procedure

```bash
cd game/
# After merging to main:
git tag -a v<MAJOR>.<MINOR>.<PATCH> -m "<tag message>"
# Example (PI completion):
git tag -a v0.2.0 -m "PI-002 completion"
# Example (hotfix):
git tag -a v0.2.1 -m "CR-005 hotfix: Fix null pointer in payment callback"
```

### Build System Integration

- `build.gradle.kts` carries a `-SNAPSHOT` version during development (e.g., `0.2.0-SNAPSHOT`)
- The **git tag is authoritative** for released versions
- DEV updates the `-SNAPSHOT` version in `build.gradle.kts` at PI boundaries
- Hotfix patches do **not** require a version bump in `build.gradle.kts`
