# TICKET-<NNN>-<MM>: <Ticket Title>

## Epic: EPIC-<NNN>
## Stakeholder Request: _Reference or summary of the original stakeholder request from the epic_
## Status: `backlog`
## Story Points: _X_
## Assigned To: _DEV name or unassigned_
## Sprint: SPRINT-<NNN> or `unassigned`

## Traceability

- **Stakeholder request**: _Original request (from EPIC-<NNN> > Stakeholder Request)_
- **Epic**: [EPIC-<NNN>](../epics/EPIC-<NNN>.md)
- **Requirements addressed**: REQ-<NNN>-XX, REQ-<NNN>-XX
- **Branch**: `ticket/EPIC-<NNN>-<MM>` from `epic/EPIC-<NNN>`

## Description

_What needs to be done and why. Reference the epic requirements this ticket addresses._

## Acceptance Criteria

<!-- Each criterion must be independently testable -->

- [ ] **AC-01**: _When [condition], then [expected result]_
- [ ] **AC-02**: _When [condition], then [expected result]_
- [ ] **AC-03**: _When [condition], then [expected result]_

## Technical Notes

_Implementation hints, suggested approach, or constraints. Optional but helpful._

## Dependencies

- _Other tickets that must be completed before this one_
- _External dependencies (APIs, libraries, etc.)_

## SA Consultation Record

<!-- SM must consult SA when a ticket touches multiple modules or introduces new
     patterns. DEV must consult SA before introducing new libraries, patterns, or
     structural changes during implementation. Record all consultations here. -->

- **SA consulted at refinement**: Yes / No / Not required
- **Consultation trigger**: _Multiple modules / new patterns / none_
- **SA guidance**: _Summary of SA's input (or "N/A")_
- **SA consulted during implementation**: _Record any DEV-SA consultations here_

## Definition of Done

This is the **single source of truth** for ticket completion. A ticket is done when:

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-<NNN>-<MM>]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: All code branches are in the `game/` submodule (see [BRANCHING.md](../../BRANCHING.md))
- **Epic branch**: `epic/EPIC-<NNN>`
- **Ticket branch**: `ticket/EPIC-<NNN>-<MM>`
- **Commit prefix**: `[TICKET-<NNN>-<MM>]` (see [BRANCHING.md](../../BRANCHING.md) for conventions)

## Re-estimation

<!-- If during implementation this ticket turns out to be significantly larger than
     estimated, DEV must notify SM immediately. SM may:
     - Re-estimate the ticket (update Story Points above with reason)
     - Split the ticket into smaller tickets
     - Adjust the sprint plan
     Document the reason here if re-estimation occurs. -->

- **Original estimate**: _X_ points
- **Re-estimated to**: _Y_ points (if applicable)
- **Reason**: _Why the estimate changed_
- **Split into**: _TICKET-NNN-XX, TICKET-NNN-XX (if applicable)_

## Learnings

<!-- REQUIRED before marking ticket as done. See KNOWLEDGE-SHARING.md -->
<!-- Record what you learned during implementation: surprises, gotchas, approaches
     that worked or failed, things you'd do differently. -->
<!-- If a learning applies broadly, also add it to KNOWLEDGE.md -->
<!-- For trivial tickets (1-2 points with no surprises), a single sentence is acceptable,
     e.g., "Straightforward implementation, estimate was accurate, no surprises." -->

### What worked well

- _Approach, technique, or decision that proved effective and why_

### What didn't work / surprised me

- _Unexpected behavior, wrong assumption, failed approach and what replaced it_

### For future reference

- _Advice for anyone working on similar tickets in the future_

### Promoted to KNOWLEDGE.md

- _Reference (if any learnings were promoted)_ | _None_

---

**Created by**: SM
**Date**: YYYY-MM-DD
**Estimated by**: SM
**Consulted**: _List roles consulted (e.g., SA for technical approach, DEV for effort check)_
