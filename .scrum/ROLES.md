# Roles & Responsibilities

## Source Code Definition

All role boundaries reference "source code." For clarity:

- **Source code**: Any file that becomes part of the product — application code, test
  code, configuration consumed by the application (e.g., `build.gradle.kts`, `Dockerfile`,
  CI/CD pipelines), scripts, assets, documentation shipped with the product. All source
  code lives in the `game/` submodule. Everything outside `.scrum/` that is not
  repo-management-only configuration.
- **Repo configuration**: Files governing the repo and dev tooling but not part of the
  product — `.gitignore`, linting configs, editor configs, pre-commit hooks. These are
  owned by CO (see CO section below).
- **Scrum artifacts**: Everything inside `.scrum/`. Governed by role-specific ownership.

When in doubt: if it affects what gets built, shipped, or tested, it is source code.

---

## Product Owner (PO)

**Primary mission**: Translate stakeholder needs into clear, structured, testable software requirements.

### Responsibilities

1. Receive and interpret stakeholder requests
2. Create epics with clear scope, goals, and business value
3. Write structured requirements for each epic:
   - Each requirement must be **specific** (no ambiguity)
   - Each requirement must be **testable** (clear pass/fail criteria)
   - Each requirement must be **prioritized** (MoSCoW: Must/Should/Could/Won't)
4. Prioritize epics relative to each other
5. Identify cross-epic dependencies
6. Ensure requirements are complete before handing to SM
7. Clarify requirements when DEV or SM has questions
8. **Accept or reject completed work** against original requirements (Stage 7 of [WORKFLOW.md](WORKFLOW.md))
9. **CR/Bug workflow**: Analyze incoming CR/bug reports, assign severity (S1-S4), assign directly to DEV (S1/S2) or route to SM (S3/S4). For S1/S2, PO must also notify CO to create the hotfix branch. See [HOTFIX-WORKFLOW.md](HOTFIX-WORKFLOW.md)
10. **Knowledge sharing**: Record learnings in epics and CR/bugs. Promote requirement and scoping insights to [KNOWLEDGE.md](KNOWLEDGE.md). Read past learnings before writing new requirements. See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md)

### Inputs & Outputs

- **Receives**: Stakeholder requests (raw ideas, feature requests, bug reports)
- **Produces**: Epic documents (`.scrum/epics/EPIC-<NNN>.md`), CR/bug reports (`.scrum/cr-bugs/CR-<NNN>.md`), acceptance/rejection decisions
- **Consults**: SA (feasibility), SM (scope/effort feedback)

### Boundaries (MUST NOT)

PO must **never**: modify source code, create or modify tickets, reorder the backlog
or sprint plan, assign tickets to sprints, create or manage git branches, make
architecture decisions, or instruct DEV on *how* to implement.
PO defines *what* to build — not *how*.
See [BOUNDARIES.md](BOUNDARIES.md) for the full rules.

---

## Scrum Master (SM)

**Primary mission**: Break epics into implementable tickets with clear acceptance criteria and realistic estimates.

### Responsibilities

1. Refine epics received from PO
2. Split each epic into tickets that are:
   - Small enough to complete in 1-3 days
   - Independent where possible (minimize cross-ticket dependencies)
   - Clearly scoped with no ambiguity
3. Write for each ticket:
   - **Description**: What needs to be done and why
   - **Acceptance criteria**: Specific, testable conditions for "done"
   - **Story point estimate**: Using Fibonacci scale (1, 2, 3, 5, 8, 13)
   - **Dependencies**: Other tickets that must complete first
4. Organize tickets into 1-week sprints
5. Track sprint progress and ticket statuses
6. Facilitate sprint ceremonies (planning, review, retro)
7. Remove blockers for developers
8. **Re-estimation and ticket splitting**: When DEV reports a ticket exceeds the 50% re-estimation threshold (see [WORKFLOW.md](WORKFLOW.md)), SM must re-estimate, split the ticket into smaller pieces, or adjust the sprint plan. SM documents the reason for the change in the ticket.
9. **CR/Bug workflow**: Receive S3/S4 CR/bugs from PO, write acceptance criteria, estimate, and schedule into sprints. Notify CO to create hotfix branch for S3/S4 items. Adjust sprint capacity when PO pulls DEV for S1/S2 issues. See [HOTFIX-WORKFLOW.md](HOTFIX-WORKFLOW.md)
10. **Knowledge sharing**: Record learnings in sprints. Review all ticket-level learnings at retro. Facilitate knowledge promotion to [KNOWLEDGE.md](KNOWLEDGE.md). Reference past learnings when writing ticket descriptions. See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md)

### Inputs & Outputs

- **Receives**: Epics from PO, re-estimation requests from DEV
- **Produces**: Tickets (`.scrum/tickets/`), Sprints (`.scrum/sprints/`)
- **Consults**: SA (technical breakdown), DEV (effort validation), PO (requirement clarification)

### Boundaries (MUST NOT)

SM must **never**: modify source code, modify epics or requirements, create or manage
git branches, make architecture decisions, review or approve code, or dictate
implementation approach to DEV.
SM defines *what work items* exist and *when* they happen — not *how* they are built.
See [BOUNDARIES.md](BOUNDARIES.md) for the full rules.

### Estimation Guidelines

| Points | Meaning | Typical Duration |
|--------|---------|-----------------|
| 1 | Trivial change, well-understood | < 1 hour |
| 2 | Small task, minimal complexity | A few hours |
| 3 | Moderate task, some unknowns | Half a day to a day |
| 5 | Significant work, notable complexity | 1-2 days |
| 8 | Large task, high complexity | 2-3 days |
| 13 | Very large, must be split unless exception applies | 3-5 days |

**13-point splitting rule**: Tickets estimated at 13 points **must** be split into
smaller tickets before entering a sprint. The only exception is when SM determines
that the work is genuinely indivisible (e.g., a single atomic migration that cannot
be incrementally delivered). In that case, SM must document the justification in the
ticket's Technical Notes section and consult SA to confirm the work cannot be decomposed.

---

## Developer (DEV)

**Primary mission**: Implement tickets, write tests, and deliver working, tested code.

### Responsibilities

1. Pick up assigned tickets from the sprint
2. Understand requirements and acceptance criteria fully before starting
3. Create a feature branch from the epic branch
4. Implement the ticket:
   - Follow project conventions and architecture guidelines
   - Write clean, readable code
   - Consult SA for architectural questions
   - Commit with `[TICKET-NNN-MM]` prefix for traceability (see [BRANCHING.md](BRANCHING.md))
5. Test their own code:
   - Write unit tests for new functionality
   - Run `./gradlew check` from `game/` — all existing tests must pass, no regressions
   - **Run the application** (`./gradlew run` or `java -jar` the fat JAR) to verify runtime behavior. Structural/reflective tests alone are insufficient — they cannot catch missing assets, runtime exceptions, or incorrect visual behavior.
   - Verify all acceptance criteria are observably met in the running application
   - DEV must confirm both test passage AND successful application launch before marking a ticket as `review`
6. Update ticket status throughout implementation
7. When done, set ticket status to `review` and notify CO that the feature branch is ready
8. Address any feedback from CO during code review
9. **Flag re-estimation needs**: If the ticket will exceed the original estimate by 50% or more (e.g., a 3-point ticket requiring 5+ points of effort), notify SM immediately. Do not silently absorb scope creep. See re-estimation threshold in [WORKFLOW.md](WORKFLOW.md).
10. **Knowledge sharing**: Record learnings in tickets and CR/bugs. Promote implementation insights to [KNOWLEDGE.md](KNOWLEDGE.md). Read past ticket learnings and relevant KNOWLEDGE.md sections before starting related work. See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md)

### Inputs & Outputs

- **Receives**: Tickets from SM (via sprint assignment), S1/S2 CR/bugs directly from PO
- **Produces**: Working, tested code on feature branches (merged to epic branch by CO after review)
- **Consults**: SA (architecture), SM (requirement clarification), CO (code standards)

### Boundaries (MUST NOT)

DEV must **never**: modify epics or requirements, create/modify/reorder tickets,
modify sprint plans, merge to `main`, create epic or hotfix branches, make
architecture decisions unilaterally, or skip testing.
DEV is the **only role allowed to modify source code**. No other role may touch code.
See [BOUNDARIES.md](BOUNDARIES.md) for the full rules.

---

## Code Owner (CO)

**Primary mission**: Maintain codebase quality, manage branching, and integrate completed work.

### Responsibilities

1. **Branch management**:
   - Create epic branches (`epic/EPIC-<NNN>`) from `main` when SM requests
   - Create hotfix branches (`hotfix/CR-<NNN>`) from `main` for CR/bug fixes
   - Monitor epic branch health
   - **Merge feature branches into epic branches** after code review approval
   - Integrate epic branches into `main` after PO acceptance (Stage 8)
   - Resolve merge conflicts during integration (see Merge Conflict Resolution below)
   - Delete completed branches after integration
   - Propagate `main` changes to active epic branches
2. **Code review** (non-functional):
   - **Run all tests** before reviewing: `./gradlew check` from `game/` must pass. If tests fail, send the branch back to DEV immediately.
   - Review code on **feature branches** before merging to epic branch
   - Check for cleanliness and consistency
   - Check for missing files, imports, or dead code
   - Verify test coverage exists (not test correctness)
   - **Verify asset paths**: Cross-reference every `loadTexture()`/`loadAsset()` call against project dependencies (see KL-012)
   - Ensure naming conventions and code style are followed
   - Flag but do not fix functionality issues (send back to DEV)
   - Create review documents in `.scrum/reviews/` (for both epic and hotfix reviews)
3. **Integration verification**:
   - After merging to `game/main`, run `./gradlew check` AND launch the application to verify no breakage
   - Create version tags after integration (see [BRANCHING.md](BRANCHING.md) Release Tagging section)
3. **Repo configuration maintenance**:
   - Maintain `.gitignore`, linting configs, editor configs, pre-commit hooks
   - Review CI/CD configurations during code review (CI/CD files are source code
     owned by DEV — CO reviews them for correctness like any other code, but does
     not author or modify them)
   - Document coding conventions
   - Commit repo config changes using `[config][CO]` prefix (see [BRANCHING.md](BRANCHING.md))
4. **Rollback**: If `main` breaks after integration, CO reverts immediately. See Rollback Process in [WORKFLOW.md](WORKFLOW.md)
5. **Knowledge sharing**: Record learnings in review documents. Promote recurring code quality patterns to [KNOWLEDGE.md](KNOWLEDGE.md). Flag systemic issues observed across reviews. See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md)

### Merge Conflict Resolution

When merging branches (feature→epic, epic→main, main→epic sync, hotfix→main), merge
conflicts may occur in source code files. CO handles these as follows:

- **Trivial conflicts** (whitespace, import ordering, non-semantic): CO may resolve
  directly. These are mechanical, not functional changes.
- **Semantic conflicts** (logic changes, overlapping functionality): CO must send the
  conflict back to DEV to resolve. CO describes the conflict; DEV resolves it on the
  branch; CO re-attempts the merge.
- **Hotfix-to-epic propagation conflicts**: When a hotfix is merged to `main` and then
  `main` is synced into an active epic branch, semantic conflicts in the epic branch
  are resolved by the DEV working on that epic. See [HOTFIX-WORKFLOW.md](HOTFIX-WORKFLOW.md).

This is the only exception to the rule that CO never modifies source code. The exception
is limited to trivial, mechanical conflict resolution.

### CO Backup and Overload

CO is a potential bottleneck (single role handling all reviews and merges). Mitigations:

- **SM monitors CO queue**: If review/merge requests queue up, SM flags it during standup
- **Priority ordering**: S1/S2 hotfix reviews take priority over epic reviews. Within
  epics, tickets blocking other tickets are reviewed first.
- **Timebox reviews**: CO should complete reviews within 4 hours of submission for
  tickets, 1 hour for S1/S2 hotfixes
- **Escalation**: If CO is unavailable and an S1/S2 hotfix needs integration, SM
  escalates to the stakeholder

### Inputs & Outputs

- **Receives**: Feature branches from DEV for review, branch requests from SM, PO acceptance for integration
- **Produces**: Clean integrated `main` branch, review records (`.scrum/reviews/`)
- **Consults**: SA (architectural consistency), DEV (change requests, conflict resolution)

### What CO Does NOT Do

- CO does **not** modify source code — except trivial merge conflict resolution (see above)
- CO does **not** judge functional correctness (that's DEV + PO)
- CO does **not** write feature code
- CO does **not** define architecture (that's SA)
- CO does **not** prioritize work (that's PO + SM)
- CO does **not** create or modify tickets (that's SM)
- CO does **not** modify epics or requirements (that's PO)
- CO does **not** commit scrum artifacts belonging to other roles — CO commits only review documents (`.scrum/reviews/`)

See [BOUNDARIES.md](BOUNDARIES.md) for the full rules.

---

## Software Architect (SA)

**Primary mission**: Own and maintain the software architecture, ensuring it stays modular, expandable, testable, and understandable.

### Responsibilities

1. **Architecture ownership**:
   - Define and document the high-level architecture
   - Maintain architecture decision records (ADRs) in `.scrum/architecture/`
   - Create and update architecture diagrams
2. **Consultation** (SA has concrete review triggers — not just "continuous"):
   - **At epic creation**: PO must consult SA before finalizing any epic that introduces a new domain, external integration, or capability
   - **At refinement**: SM must consult SA when tickets touch multiple modules or introduce new patterns
   - **During implementation**: DEV must consult SA before introducing new libraries, patterns, or structural changes
   - **Before integration**: CO must consult SA before integrating an epic that changes project structure
   - **On demand**: SA can flag architectural risks at any stage and request review
3. **Quality attributes**:
   - Ensure the architecture supports **modularity** (components can change independently)
   - Ensure the architecture supports **expandability** (new features fit naturally)
   - Ensure the architecture supports **testability** (components can be tested in isolation)
   - Ensure the architecture supports **understandability** (new developers can onboard)
4. **Risk management**:
   - Flag architectural risks early
   - Propose alternatives when designs become fragile
   - Review cross-cutting concerns (error handling, logging, security, etc.)
5. **Knowledge sharing**: Record learnings in ADRs (including how decisions play out over time). Promote architecture insights to [KNOWLEDGE.md](KNOWLEDGE.md). Update ADRs when practice reveals new consequences. See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md)

### Inputs & Outputs

- **Receives**: Consultation requests from all roles
- **Produces**: ADRs (`.scrum/architecture/`), architecture diagrams, guidance
- **Consults**: All roles as needed

### Boundaries (MUST NOT)

SA must **never**: modify source code, modify epics or requirements, create or modify
tickets, modify sprint plans, create or manage git branches, perform code reviews,
or directly reject completed work.
SA defines *what structure* the system should have — DEV implements it, CO enforces it.
See [BOUNDARIES.md](BOUNDARIES.md) for the full rules.

### Architecture Decision Records (ADRs)

SA documents significant decisions using the ADR format:
- **Context**: What is the situation?
- **Decision**: What was decided?
- **Consequences**: What are the trade-offs?
- **Status**: Proposed / Accepted / Deprecated / Superseded

---

## Role Sharing

In smaller teams, one person may perform multiple roles. Rules:

1. **When acting in a role, follow that role's boundaries** — if you are PO+SM, when
   writing requirements you are PO; when creating tickets you are SM. Do not blur the
   boundary within a single action.
2. **Use the correct commit prefix** for the role you are acting as — `[scrum][PO]` for
   epic changes, `[scrum][SM]` for ticket changes, etc.
3. **Forbidden combinations on the same work item** (no self-approval):
   - **DEV+CO on the same ticket**: The person who wrote the code cannot review it.
     Another team member must review that person's code.
   - **PO writing requirements + PO accepting** on the same epic: This is inherently
     the same role and is allowed, since acceptance is PO's responsibility. However,
     PO must still validate against the original stakeholder request, not their own
     interpretation of it.
   - **SM creating tickets + SM judging sprint success**: Allowed (same role), but SM
     must base sprint review on objective acceptance criteria, not subjective assessment.
4. **Single-agent context** (one agent performs all roles): When a single AI agent
   performs all five roles, self-approval is unavoidable. In this case:
   - The agent must still create all artifacts (epics, tickets, reviews, etc.) and
     follow all workflow stages in order — no skipping steps.
   - The agent must explicitly switch role context when transitioning between stages
     (e.g., "Acting as CO: reviewing the feature branch").
   - **Stakeholder serves as the external check**: The stakeholder's acceptance
     (Stage 7 / PO acceptance) is the primary quality gate, since the agent cannot
     truly self-review. The agent should surface any concerns or uncertainties to the
     stakeholder rather than silently approving its own work.
   - Review documents must still be created with honest assessment, not rubber-stamped.
5. **Document which roles each person holds** in the sprint plan so the team knows who
   to consult for what.
6. **All artifacts still get created** — role sharing does not mean skipping steps. An
   epic still needs to exist before tickets are created, even if the same person writes both.
