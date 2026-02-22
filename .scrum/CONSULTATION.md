# Inter-Role Consultation Guidelines

## Principle

All roles can and should consult each other. The goal is fast, clear communication
that prevents rework and misunderstandings. No role operates in isolation.

## Consultation Matrix

| Who Needs Help | Consults | About |
|---------------|----------|-------|
| PO | SA | Technical feasibility of requirements |
| PO | SM | Whether requirements are splittable and estimable |
| SM | PO | Clarification of requirements and priorities |
| SM | SA | Technical breakdown, identifying hidden complexity |
| SM | DEV | Effort sanity-check on estimates |
| DEV | SM | Clarification of acceptance criteria, re-estimation requests |
| DEV | SA | Architectural guidance, pattern selection |
| DEV | CO | Code standards, conventions, tooling |
| CO | SA | Whether code structure aligns with architecture |
| CO | DEV | Requesting changes to submitted code, conflict resolution |
| SA | PO | Understanding business context for architecture decisions |
| SA | DEV | Understanding implementation constraints |

## When to Consult

### Must Consult (mandatory)

- **PO -> SA**: Before finalizing an epic that introduces a new domain or capability
- **SM -> SA**: When a ticket touches multiple modules or introduces new patterns
- **DEV -> SA**: Before introducing a new library, pattern, or structural change
- **CO -> SA**: Before integrating an epic that changes project structure
- **DEV -> SM**: When a ticket is significantly larger than estimated (re-estimation trigger)

**Enforcement**: Mandatory consultations must be recorded in the relevant artifact's
SA Consultation Record section (see epic and ticket templates). SM must verify the
SA consultation record is filled in before moving an epic from `draft` to `refined`.
CO must verify the ticket's SA consultation record during code review when the ticket
touches multiple modules or introduces new patterns. Missing or blank mandatory
consultation records are grounds for sending the artifact back.

### Should Consult (recommended)

- **SM -> DEV**: When estimating tickets with unclear complexity
- **DEV -> CO**: When unsure about naming conventions or code organization
- **PO -> SM**: When unsure if a requirement is too large for a single ticket

### May Consult (optional)

- Any role may consult any other role at any time for any reason
- When in doubt, ask — it's faster than rework

## Consultation Format

When consulting another role, provide:

1. **Context**: What you're working on (epic/ticket reference)
2. **Question**: What specific input you need
3. **Constraints**: Any deadlines or limitations
4. **Your current thinking**: What you're leaning toward (so they can react)

## Escalation

When roles disagree:

1. **First**: Try to resolve directly between the two roles
2. **Technical disputes**: Escalate to SA
3. **Requirement/priority disputes**: Escalate to PO
4. **Process disputes**: Escalate to SM
5. **Unresolvable**: Escalate to the stakeholder

The role whose domain contains the disputed decision has final authority within their
domain. See [BOUNDARIES.md](BOUNDARIES.md) for the full escalation rules.

## Question Escalation

Any role may encounter questions they cannot answer within their own domain. Questions
escalate upward through the role hierarchy until resolved. If no role can resolve the
question, it reaches the stakeholder.

### Escalation Chain

Questions follow this path, stopping at the first role that can answer:

```
DEV/CO ──→ SM ──→ PO ──→ Stakeholder
              ↗
           SA ─┘ (technical questions bypass SM, go SA → PO → Stakeholder)
```

**Concrete paths by question type**:

| Question Type | Path | Example |
|--------------|------|---------|
| Requirement clarity | DEV → SM → PO → Stakeholder | "Should jump height be configurable?" |
| Technical/architectural | DEV → SA → PO → Stakeholder | "Should we use Bullet or jME native physics?" |
| Process/scheduling | DEV → SM → Stakeholder | "Can this ticket slip to next sprint?" |
| Business/product direction | Any role → PO → Stakeholder | "Do we need multiplayer support in this map?" |
| Code standards | DEV → CO → SA → Stakeholder | "Should we enforce a max method length?" |

### Rules

1. **Always attempt to resolve at each level first** — don't skip to the stakeholder
   unless intermediate roles explicitly cannot answer.
2. **The escalating role provides full context** — the question, what was already
   considered, why it couldn't be resolved at the current level.
3. **Any role may ask questions at any time** — questions are not interruptions, they
   are risk reduction. Unanswered questions that are silently assumed lead to rework.
4. **The receiving role either answers or escalates further** — never drop a question.
   If you can't answer it, say so and pass it up with your reasoning.
5. **Stakeholder escalation is always valid** — if a question reaches PO and PO cannot
   resolve it without stakeholder input, PO must escalate. PO should not guess at
   stakeholder intent.
6. **Record the answer** — when a question is resolved, the originating role records
   the answer in the relevant artifact (ticket, epic, CR/bug) so it's not asked again.
