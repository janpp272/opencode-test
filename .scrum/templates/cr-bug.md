# CR-<NNN>: <Short Issue Title>

## Type: `bug` | `change-request`
## Status: `reported`
## Severity: `S1-blocker` | `S2-critical` | `S3-major` | `S4-minor`
## Reported By: _Stakeholder / role_
## Date Reported: YYYY-MM-DD

## Issue Description

_Clear description of the bug or change request. What is happening (or not happening)?_

## Expected Behavior

_What should happen instead?_

## Actual Behavior

_What is currently happening? Include error messages, screenshots, or logs if applicable._

## Steps to Reproduce (bugs only)

1. _Step 1_
2. _Step 2_
3. _Expected result vs actual result_

## Impact

_Who/what is affected? How many users? Is there a workaround?_

- **Affected area**: _Module, feature, or component_
- **Users affected**: _All / subset / internal only_
- **Workaround available**: Yes / No
- **Workaround description**: _If yes, describe_

## PO Analysis

### Severity Justification

_Why this severity level was assigned._

### Root Cause (if known)

_Initial assessment of what caused the issue._

### Affected Requirements

_Reference to original epic/ticket requirements if applicable._
- Epic: _EPIC-NNN (if applicable)_
- Ticket: _TICKET-NNN-MM (if applicable)_

## Assignment

- **Routing**: `direct` (S1/S2) | `via-sm` (S3/S4)
- **Assigned to**: _DEV name_
- **Sprint**: _SPRINT-NNN (S3/S4 only)_
- **Story Points**: _X (S3/S4 only, estimated by SM)_

## Acceptance Criteria

<!-- For S1/S2: PO writes minimal criteria. For S3/S4: SM writes detailed criteria. -->

- [ ] **AC-01**: _Condition for the fix to be considered done_
- [ ] **AC-02**: _Condition for the fix to be considered done_

## Branch

- **Hotfix branch**: `hotfix/CR-<NNN>`

## Resolution

- **Fix description**: _What was changed to resolve the issue_
- **Date resolved**: YYYY-MM-DD
- **Integrated to main**: YYYY-MM-DD

## PO Acceptance

<!-- PO validates the fix against acceptance criteria before CO integrates.
     Exception: S1 blockers are integrated immediately; PO performs post-integration
     verification within 4 hours. -->

- **Accepted / Rejected**: _date_
- **Verification type**: `pre-integration` (S2/S3/S4) | `post-integration` (S1)
- **If rejected**: _What acceptance criteria were not met_
- **Post-integration verification** (S1 only):
  - **Verified**: Yes / No / Pending
  - **Verified date**: YYYY-MM-DD
  - **Rollback required**: Yes / No

## Definition of Done

- [ ] Root cause identified
- [ ] Fix implemented
- [ ] Tests written / updated
- [ ] No regressions
- [ ] CO review passed
- [ ] PO accepted (pre-integration for S2/S3/S4; post-integration verification for S1)
- [ ] Hotfix branch integrated to `main`
- [ ] Learnings section filled in
- [ ] Status updated to `resolved`

## Learnings

<!-- REQUIRED before marking CR/bug as resolved. See KNOWLEDGE-SHARING.md -->
<!-- DEV records implementation learnings. PO records analysis learnings. -->
<!-- If a learning applies broadly, also add it to KNOWLEDGE.md -->

### Root cause analysis

- _What actually caused the issue? Was the initial assessment correct?_

### Prevention

- _How could this have been prevented? What check, test, or practice was missing?_

### Detection

- _How was the issue found? Could it have been caught earlier? How?_

### Process insights

- _Was the severity correct? Was the routing efficient? Any workflow friction?_

### Promoted to KNOWLEDGE.md

- _KL-XXX (if any learnings were promoted)_ | _None_

---

**Created by**: PO
**Date**: YYYY-MM-DD
