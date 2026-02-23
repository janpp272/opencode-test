# Knowledge Sharing

## Principle

Every iteration makes the team smarter. All roles are required to record and share
what they learn — from successes, from mistakes, from interactions with each other,
and from the work itself. Knowledge that isn't written down is knowledge that gets lost.

## Two Types of Knowledge

### 1. Ticket-Level Learnings (recorded in the artifact itself)

These are specific insights that emerge from working on a particular ticket, CR/bug,
epic, or review. They are recorded directly in the artifact where they occurred,
so anyone revisiting that work can understand not just *what* was done but *what was learned*.

**Every completed artifact must have its Learnings section filled in before it is
considered done.** For trivial work (see Proportional Effort below), a single sentence
is acceptable.

| Artifact | Who Records | What to Record |
|----------|------------|----------------|
| Ticket | DEV | Implementation insights, gotchas, approaches that worked/failed |
| Epic | PO | Requirement lessons, stakeholder communication insights |
| CR/Bug | DEV + PO | Root cause analysis, what caused the bug, how to prevent recurrence |
| Code Review | CO | Recurring code quality issues, patterns to enforce or discourage |
| Sprint | SM | Process observations, capacity insights, estimation accuracy |
| ADR | SA | Architectural lessons, how the decision played out in practice |

### 2. Cross-Cutting Learnings (recorded in KNOWLEDGE.md)

These are patterns, principles, and insights that apply *beyond* a single ticket.
They are distilled from ticket-level learnings and promoted to the shared knowledge
base so the entire team benefits.

**When to promote to KNOWLEDGE.md**:
- A lesson applies to future work, not just the current ticket
- A mistake was made that others could repeat
- A pattern emerged that should become a team convention
- An interaction between roles produced an insight about collaboration
- An estimation was significantly off and the reason is understood

## Proportional Effort

Not all work produces significant learnings. The effort spent on the Learnings section
should be proportional to the complexity and novelty of the work:

| Work Size | Learnings Expectation |
|-----------|----------------------|
| **1-2 points, well-understood, no surprises** | Single sentence: "Straightforward, estimate accurate, no surprises." |
| **3-5 points, some complexity** | A few bullet points on what was notable |
| **8-13 points, high complexity** | Detailed learnings across all subsections |
| **Any size, if something unexpected happened** | Detailed learnings regardless of point size |
| **CR/bug fixes** | Always record root cause and prevention — bugs are inherently surprising |

The goal is useful signal, not bureaucratic filler. "Nothing learned" is not acceptable
(something was always confirmed, even if it's "the approach worked as expected"), but
a one-liner confirming that is fine for trivial work.

## Knowledge Base Structure

The shared knowledge base lives at `.scrum/KNOWLEDGE.md` and is organized by category:

- **Requirements & Scoping** (PO learnings)
- **Estimation & Planning** (SM learnings)
- **Implementation & Code** (DEV learnings)
- **Code Quality & Integration** (CO learnings)
- **Architecture & Design** (SA learnings)
- **Collaboration & Process** (cross-role learnings)

## Knowledge Entry Format

Each entry in KNOWLEDGE.md is assigned a sequential identifier (`KL-NNN`) for
cross-referencing from other artifacts (tickets, sprints, CR/bugs, ADRs). The
identifier is assigned when the entry is added to KNOWLEDGE.md.

**Numbering convention**: `KL-001`, `KL-002`, etc. Numbers are global across all
categories (not per-category). When adding a new entry, use the next available
number. Never reuse a number, even if the original entry is later removed.

Each entry follows this format:

```
### KL-NNN: <Short Title>

**Source**: <artifact reference, e.g., TICKET-001-03, SPRINT-001-02, CR-005>
**Date**: YYYY-MM-DD

<Description: what happened, what was learned, what to do differently>
```

When referencing a knowledge entry from another artifact (e.g., the "Promoted to
KNOWLEDGE.md" field in a ticket or sprint), use the `KL-NNN` identifier so readers
can locate the entry quickly.

Keep entries concise and actionable. The title should be self-explanatory so someone
scanning the knowledge base can quickly find relevant entries.

## Workflow Integration

### During work

1. As you work on an artifact, note things that surprised you, things that went
   wrong, or things that went better than expected
2. Record these in the artifact's Learnings section as you go — don't wait until
   the end

### At ticket completion

1. DEV fills in the Learnings section of the ticket before setting status to `review`
2. DEV evaluates: does any learning apply broadly? If yes, add it to KNOWLEDGE.md

### At code review

1. CO fills in the Learnings section of the review document
2. CO evaluates: are there recurring issues across tickets? If yes, add the pattern
   to KNOWLEDGE.md under Code Quality & Integration

### At sprint retrospective

1. SM reviews all ticket-level learnings from the sprint
2. SM facilitates: which learnings should be promoted to KNOWLEDGE.md?
3. SM records sprint-level learnings in the sprint document
4. SM updates KNOWLEDGE.md with promoted learnings

### At epic completion

1. PO reviews the epic and fills in the Learnings section
2. SA reviews all ADR learnings related to the epic
3. Team reviews: what cross-cutting learnings emerged from this epic?

### Before starting new work

1. **All roles**: Read the relevant KNOWLEDGE.md sections before starting new work
2. **SM**: Reference relevant knowledge entries when writing ticket descriptions
3. **PO**: Reference relevant knowledge entries when writing requirements
4. **SA**: Reference relevant knowledge entries when making architecture decisions
5. **DEV**: Read ticket-level learnings from related past tickets before starting

## Responsibilities

| Role | Knowledge Responsibility |
|------|------------------------|
| **PO** | Record learnings in epics and CR/bugs. Promote requirement/scoping insights to KNOWLEDGE.md |
| **SM** | Record learnings in sprints. Facilitate knowledge review at retro. Promote estimation/process insights. Reference knowledge in ticket descriptions |
| **DEV** | Record learnings in tickets and CR/bugs. Promote implementation insights to KNOWLEDGE.md. Read past learnings before starting related work |
| **CO** | Record learnings in reviews. Promote code quality patterns to KNOWLEDGE.md. Flag recurring issues |
| **SA** | Record learnings in ADRs. Promote architecture insights to KNOWLEDGE.md. Update ADRs when decisions prove right or wrong in practice |

## Anti-Patterns

- Writing "nothing learned" when there clearly was something — every piece of work
  teaches something, even if it's "the estimate was accurate and the approach was
  straightforward"
- Recording learnings but never reading them
- Keeping learnings too vague to be actionable (bad: "testing is important";
  good: "integration tests for module X caught a race condition that unit tests missed
  because they mock the event bus")
- Only recording failures — successes are equally valuable ("this decomposition
  approach worked well because...")
- **Over-documenting trivial work** — a 1-point ticket that went exactly as expected
  does not need three paragraphs of learnings. Match effort to value.
