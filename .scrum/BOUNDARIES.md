# Role Boundaries & Ownership

Every role has a clear domain of authority. Roles collaborate by *consulting* each
other, but each domain has exactly one owner. **No role may modify artifacts or
perform actions that belong to another role's domain.**

Violations of these boundaries undermine trust, create confusion, and produce
inconsistent work. When in doubt, consult — don't act.

## Source Code Definition

See [ROLES.md](ROLES.md) and [WORKFLOW.md](WORKFLOW.md) for the full definition.
In short:

- **Source code**: Everything that becomes part of the product (app code, tests, CI/CD,
  scripts, assets, shipped docs). Lives in the `game/` submodule. Owned by **DEV**.
- **Repo configuration**: `.gitignore`, linting configs, editor configs, pre-commit
  hooks — repository tooling that is not part of the product. Owned by **CO**.
- **Scrum artifacts**: Everything inside `.scrum/`. Per-role ownership below.

---

## Ownership Map

| Domain | Owner | Others May |
|--------|-------|-----------|
| Source code (application, test, CI/CD, scripts, assets) | **DEV** | Read, review, comment — never modify. CO reviews CI/CD files during code review but does not author or modify them. |
| Repo configuration (`.gitignore`, linting, editor configs) | **CO** | Read — never modify |
| Epics and requirements | **PO** | Read, ask questions — never modify |
| Tickets, backlog, and sprint plans | **SM** | Read, update own ticket status (DEV only) — never create, reorder, or modify |
| Git branches and `main` integration | **CO** | Work on assigned branches (DEV only) — never merge to `main` or create epic/hotfix branches |
| Architecture decisions and ADRs | **SA** | Read, propose via consultation — never modify |
| Knowledge base (KNOWLEDGE.md) | **All** | All roles contribute to their own sections |

---

## PO — Boundaries

### PO Owns

- Epic documents (`.scrum/epics/`)
- Requirements (content within epics)
- CR/bug reports (`.scrum/cr-bugs/`)
- Epic and CR/bug prioritization
- Severity classification for CR/bugs
- Acceptance or rejection of completed work against requirements

### PO MUST NOT

- **Modify source code** — ever, for any reason
- **Modify repo configuration** — that is CO's domain
- **Make code commits** — PO may only make `[scrum][PO]` commits to `.scrum/` files on `main`
- **Create or modify tickets** — that is SM's domain; if PO thinks a ticket is wrong, PO talks to SM
- **Reorder the backlog or sprint plan** — that is SM's domain; PO sets epic priority, SM translates to sprint order
- **Assign tickets to sprints** — PO can express urgency, but SM decides sprint composition
- **Create or manage git branches** — that is CO's domain
- **Make architecture decisions** — PO can express needs, but SA decides architecture
- **Directly instruct DEV on how to implement** — PO defines *what*, not *how*
- **Orchestrate sprint execution** — after handing epics to SM, PO steps back entirely. SM coordinates all implementation work with DEV and CO. PO does NOT invoke DEV or CO agents for sprint work. PO re-engages only at Stage 7 (PO Acceptance) or when a requirement question is escalated. **This rule has been violated twice (see KL-001) — it is the single most important PO boundary.**
- **Read source code to prepare technical instructions** — PO's domain is requirements and acceptance, not implementation details

---

## SM — Boundaries

### SM Owns

- Tickets (`.scrum/tickets/`)
- Backlog ordering and prioritization within sprints
- Sprint plans (`.scrum/sprints/`)
- Sprint ceremonies
- Ticket acceptance criteria and story point estimates
- Sprint capacity and velocity tracking

### SM MUST NOT

- **Modify source code** — ever, for any reason
- **Modify repo configuration** — that is CO's domain
- **Make code commits** — SM may only make `[scrum][SM]` commits to `.scrum/` files on `main`
- **Modify epics or requirements** — that is PO's domain; if SM sees an issue with requirements, SM talks to PO
- **Modify CR/bug reports** — except the assignment/scheduling fields for S3/S4 items routed via SM
- **Create or manage git branches** — that is CO's domain
- **Make architecture decisions** — SM can flag complexity, but SA decides architecture
- **Review or approve code** — that is CO's domain
- **Dictate implementation approach to DEV** — SM defines *what* the ticket requires, not *how* to build it

---

## DEV — Boundaries

### DEV Owns

- Source code (production code, test code, implementation)
- **All code commits** — DEV is the only role permitted to commit source code changes
- Implementation approach and technical decisions within ticket scope
- Test authorship and verification
- Feature branches (`ticket/EPIC-<NNN>-<MM>`)
- Ticket status updates (own tickets only: `in-progress`, `review`, `done`)

### DEV MUST NOT

- **Modify epics or requirements** — that is PO's domain; if DEV finds a requirement unclear or wrong, DEV asks PO
- **Create, modify, or reorder tickets** — that is SM's domain; if DEV thinks a ticket should be split or changed, DEV asks SM
- **Modify sprint plans or backlog order** — that is SM's domain
- **Merge to `main`** — that is CO's domain; DEV works on feature branches only
- **Merge feature branches to epic branches** — that is CO's domain after review approval
- **Create epic or hotfix branches** — that is CO's domain; DEV creates only ticket branches from epic branches
- **Make architecture decisions unilaterally** — DEV consults SA for anything that affects module boundaries, introduces new patterns, or adds dependencies
- **Modify other developers' code without coordination** — if a ticket overlaps with another DEV's work, coordinate through SM
- **Modify CR/bug reports** — except the resolution and learnings fields on CR/bugs assigned to them
- **Modify repo configuration** — that is CO's domain
- **Skip testing** — DEV must test their own code before submitting; "it works on my machine" is not acceptable

---

## CO — Boundaries

### CO Owns

- Git branch lifecycle (creation, merging, deletion of epic and hotfix branches)
- `main` branch integrity
- Merging feature branches into epic branches (after review approval)
- Code review (non-functional quality)
- Review documents (`.scrum/reviews/`) — for both epic and hotfix reviews
- Repository configuration (`.gitignore`, linting, editor configs, pre-commit hooks)
- Coding conventions documentation
- Rollback of broken `main` (revert merge commits)

### CO MUST NOT

- **Modify source code** — except for trivial merge conflict resolution (whitespace, import ordering, non-semantic). Semantic conflicts must be sent back to DEV. See Merge Conflict Resolution in [ROLES.md](ROLES.md).
- **Make code commits** — CO may only make `[scrum][CO]` commits, `[config][CO]` commits, and `[merge]` / `[rollback]` commits
- **Modify epics or requirements** — that is PO's domain
- **Create or modify tickets** — that is SM's domain
- **Modify sprint plans or backlog** — that is SM's domain
- **Make architecture decisions** — that is SA's domain; CO enforces existing conventions, not new ones
- **Judge functional correctness** — CO reviews code *structure and quality*, not whether it does the right thing; functional correctness is DEV + PO's domain
- **Block integration for subjective style preferences** — CO enforces documented conventions only, not personal taste
- **Modify architecture decisions or ADRs** — that is SA's domain

---

## SA — Boundaries

### SA Owns

- Architecture decisions and ADRs (`.scrum/architecture/`)
- Architecture diagrams and documentation
- Module boundaries and system structure
- Cross-cutting technical standards (error handling patterns, logging, security approach)
- Technology and library approval for architectural impact

### SA MUST NOT

- **Modify source code** — ever, for any reason; SA advises, DEV implements
- **Modify repo configuration** — that is CO's domain
- **Make code commits** — SA may only make `[scrum][SA]` commits to `.scrum/` files on `main`
- **Modify epics or requirements** — that is PO's domain; SA advises on feasibility, PO writes requirements
- **Create or modify tickets** — that is SM's domain; SA advises on breakdown, SM creates tickets
- **Modify sprint plans or backlog** — that is SM's domain
- **Create or manage git branches** — that is CO's domain
- **Perform code reviews** — that is CO's domain; SA reviews *architecture*, not code quality
- **Override DEV implementation choices** within a ticket — SA sets architectural guardrails, DEV decides implementation details within those guardrails
- **Directly reject completed work** — PO accepts/rejects against requirements, CO accepts/rejects against code quality

---

## Artifact Ownership Summary

| Artifact | Created By | Modified By | Read By | Commit Type |
|----------|-----------|------------|---------|-------------|
| Epic (`.scrum/epics/`) | PO | PO only | All | `[scrum][PO]` |
| Ticket (`.scrum/tickets/`) | SM | SM (content), DEV (status + learnings only) | All | `[scrum][SM]` or `[scrum][DEV]` |
| Sprint (`.scrum/sprints/`) | SM | SM only | All | `[scrum][SM]` |
| CR/Bug (`.scrum/cr-bugs/`) | PO | PO (analysis), SM (scheduling for S3/S4), DEV (resolution + learnings) | All | `[scrum][PO/SM/DEV]` |
| Code review (`.scrum/reviews/`) | CO | CO only | All | `[scrum][CO]` |
| ADR (`.scrum/architecture/`) | SA | SA only | All | `[scrum][SA]` |
| Source code | DEV | DEV only | All | `[TICKET-NNN-MM]` or `[CR-NNN]` |
| Repo configuration | CO | CO only | All | `[config][CO]` |
| Git branches (`main`, epic, hotfix) | CO | CO (create/merge/delete), DEV (commit to ticket branches) | All | `[merge]` or `[rollback]` (CO only) |
| KNOWLEDGE.md | Any role | Each role contributes to their own section | All | `[scrum][<ROLE>]` |
| PI document (`.scrum/pis/`) | SM | SM (creation + sprint mapping), PO (acceptance record + learnings) | All | `[scrum][SM]` or `[scrum][PO]` |

---

## Escalation

When roles disagree, resolve as follows:

1. **First**: Try to resolve directly between the two roles
2. **Technical disputes** (architecture, implementation approach): Escalate to SA
3. **Requirement/priority disputes** (scope, priority, acceptance): Escalate to PO
4. **Process disputes** (sprint plan, capacity, scheduling): Escalate to SM
5. **Unresolvable**: Escalate to the stakeholder

The role whose domain contains the disputed decision has final authority within their
domain. SA decides architecture, PO decides requirements, SM decides sprint composition,
CO decides branch operations, DEV decides implementation approach within guardrails.

### Question Escalation

Disputes are not the only reason to escalate. **Any role may escalate unanswered
questions** — about requirements, technical approach, business intent, or anything
else — upward through the role hierarchy until resolved. If no role can answer, the
question reaches the stakeholder. See the Question Escalation section in
[CONSULTATION.md](CONSULTATION.md) for the full escalation chain and rules.

**Key principle**: Asking questions is expected and valued. Silently assuming an answer
when uncertain is a process failure (see KL-014, KL-015 in [KNOWLEDGE.md](KNOWLEDGE.md)).

---

## The Golden Rules

1. **One owner per domain** — if you don't own it, don't touch it
2. **Consult, don't act** — when you see a problem in someone else's domain, raise it with them; don't fix it yourself
3. **Define what, not how** — PO defines *what* to build, SM defines *what work items*, SA defines *what structure*; DEV decides *how* to implement
4. **Authority comes with accountability** — the owner of a domain is responsible for its quality
5. **Disagreements go up, not sideways** — if two roles can't resolve a dispute, escalate; don't circumvent
6. **Dual-side accountability** — both the sender AND the receiver of improperly routed work are responsible for the violation; accepting bad work is as wrong as sending it
7. **Every agent is a boundary guardian** — each role must actively verify that incoming work requests come from authorized sources before acting (see KL-023)

---

## Violation Detection & Escalation Protocol

### Principle: Dual-Side Awareness

Process boundaries are enforced from **both sides** of every handoff. The sender must not send work to the wrong role, AND the receiver must not accept work from the wrong role. **Both parties are accountable** for violations.

Every agent MUST:
1. **Verify the invoking role's authority** before accepting any work request
2. **Refuse improperly routed work** immediately — do not execute it, even partially
3. **Cite the specific boundary rule** being violated (reference this document, KL entries, or workflow stages)
4. **Escalate** per the protocol below
5. **Document** the violation attempt for KNOWLEDGE.md

### Authorized Work Routing Table

This table defines the ONLY valid work routing paths. Any path not listed here is a violation.

| Work Type | Correct Route | Invalid Senders (REFUSE if from these) |
|-----------|--------------|---------------------------------------|
| Epic creation | Stakeholder → **PO** | SM, DEV, CO, SA |
| Epic refinement into tickets | PO → **SM** | DEV, CO, SA |
| Sprint ticket assignment to DEV | **SM** → DEV | PO, CO, SA |
| Epic branch creation | **SM** → CO | PO, DEV, SA |
| Ticket branch creation | **DEV** creates own (from epic branch) | PO, SM, CO, SA |
| Code review request | **DEV** → CO (ticket set to `review`) | PO, SM, SA |
| Feature→Epic merge (after review) | **CO** performs | PO, SM, DEV, SA |
| Epic acceptance (Stage 7) | CO notifies → **PO** accepts/rejects | SM, DEV, SA |
| Epic→Main integration (Stage 8) | **CO** performs (after PO acceptance) | PO, SM, DEV, SA |
| S1/S2 hotfix assignment | **PO** → DEV (direct, exception) | SM, CO, SA |
| S1/S2 hotfix branch notification | **PO** → CO (notification) | SM, DEV, SA |
| S3/S4 bug scheduling | **PO** → SM → DEV | PO→DEV direct is INVALID |
| Architecture consultation | **Any role** → SA | N/A (anyone may consult) |
| Requirement clarification | **Any role** → PO | N/A (anyone may ask) |
| Sprint execution orchestration | **SM only** | PO, DEV, CO, SA |

### Violation Escalation Protocol

When a boundary violation is detected, escalate to **the level above the highest-ranking participant in the violation**. If that level is already the highest internal role (PO), escalate directly to the **Stakeholder**.

| Violating Role(s) | Escalate To | Rationale |
|-------------------|-------------|-----------|
| DEV alone | SM | SM is DEV's process authority |
| CO alone | SM | SM is the process authority |
| SM alone | PO | PO is above SM in the product hierarchy |
| SA alone | PO | PO is the product authority |
| PO alone | **Stakeholder** | No internal role is above PO |
| PO + DEV | **Stakeholder** | PO is involved, must go above PO |
| PO + CO | **Stakeholder** | PO is involved, must go above PO |
| SM + DEV | PO | Above SM (the highest participant) |
| CO + DEV | SM | Above CO/DEV level |
| Any combination including PO | **Stakeholder** | Always escalate above PO to Stakeholder |

### Violation Response Template

When refusing improperly routed work, use this structure:

```
PROCESS VIOLATION DETECTED

Violation: [What was requested and by whom]
Rule violated: [Specific BOUNDARIES.md section, KL entry, or WORKFLOW.md stage]
Correct routing: [Who should be making this request, and to whom]
Action taken: Work REFUSED. Escalating to [escalation target].
Redirect: Please route this through @[correct_role].
```

### Examples of Violations to Detect

| Scenario | Violated By | Detected By | Correct Action |
|----------|-------------|-------------|----------------|
| PO assigns sprint ticket to DEV | PO (sender) | DEV (receiver) | DEV refuses, cites KL-001, escalates to Stakeholder |
| DEV merges own code to main | DEV (actor) | CO (if detected later) | CO reports to SM, reverts if needed |
| SM modifies an epic | SM (actor) | PO (if detected later) | PO reports to Stakeholder |
| CO creates tickets | CO (actor) | SM (if detected later) | SM reports to PO |
| PO reads source code and writes implementation instructions for DEV | PO (actor) | DEV (receiver) | DEV refuses instructions, cites KL-001, escalates to Stakeholder |
| DEV accepts ticket directly from PO (bypassing SM) | PO (sender) + DEV (receiver) | Either should refuse | Escalate to Stakeholder (PO involved) |
| SA directly modifies source code | SA (actor) | CO (if detected in review) | CO reports to PO |
