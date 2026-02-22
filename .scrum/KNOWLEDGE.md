# Team Knowledge Base

This is the shared, cumulative knowledge base for the team. Entries are promoted here
from ticket-level learnings when they apply broadly. All roles are expected to read
relevant sections before starting new work and to contribute learnings as they emerge.

See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md) for the full knowledge sharing process.

---

## Requirements & Scoping (PO)

_Learnings about writing requirements, scoping epics, stakeholder communication._

---

## Estimation & Planning (SM)

_Learnings about estimation accuracy, sprint planning, capacity, and process._

---

## Implementation & Code (DEV)

_Learnings about implementation approaches, gotchas, patterns that work._

---

## Code Quality & Integration (CO)

_Learnings about recurring code issues, conventions to enforce, integration patterns._

---

## Architecture & Design (SA)

_Learnings about architectural decisions, patterns, trade-offs observed in practice._

---

## Collaboration & Process (Cross-Role)

_Learnings about how roles interact, communication patterns, workflow improvements._

### KL-001: PO must not orchestrate sprint execution directly

**Source**: Stakeholder escalation (prior project iteration)
**Date**: 2026-02-22

PO was directly telling DEV which tickets to implement and CO which branches to review,
bypassing SM entirely. This violates role boundaries: SM owns sprint execution, ticket
flow, and work coordination. PO defines WHAT (epics, requirements, acceptance) and
hands to SM. SM decides WHEN and coordinates WHO does the work. All agents must read
BOUNDARIES.md before acting and verify every action is within their role's domain.

**Rules**:
1. PO hands epics to SM — SM creates tickets and orchestrates sprint execution
2. PO never directly assigns work to DEV or CO (except S1/S2 CR/bugs per HOTFIX-WORKFLOW.md)
3. SM is the single orchestration point for all sprint work
4. When in doubt about authority: consult BOUNDARIES.md, then ask

### KL-002: Scrum artifacts on main are invisible to code branches — solved by submodule split

**Source**: Repository restructuring (prior project iteration)
**Date**: 2026-02-22

In a single-repo setup, `.scrum/` files committed to `main` were invisible on
`epic/*` and `ticket/*` branches created before those commits. This caused missing
sprint plans, missing tickets, and synchronization problems. The root cause is that
git branches are independent snapshots — a branch doesn't see commits made to another
branch after the branch point.

**Solution**: The repository was restructured into two repos using git submodules:
- `eng/` (outer repo) — scrum artifacts, agent configs, always on `main`
- `eng/game/` (inner repo/submodule) — source code, where branching happens

This ensures all agents always see the latest `.scrum/` files regardless of which
code branch they are working on in `game/`.
