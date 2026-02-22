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
