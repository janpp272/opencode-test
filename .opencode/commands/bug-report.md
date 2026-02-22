---
description: Report a bug or change request to the Product Owner
agent: po
---

The stakeholder is reporting a bug or change request. Here is their report:

$ARGUMENTS

Follow the PO workflow for CR/bug reports:
1. Analyze the issue described by the stakeholder
2. Determine severity (S1-Blocker, S2-Critical, S3-Major, S4-Minor) based on impact and urgency
3. Determine the next available CR number by checking `.scrum/cr-bugs/` for existing reports
4. Create the CR/bug report in `.scrum/cr-bugs/CR-<NNN>.md` using the template from `.scrum/templates/cr-bug.md`
5. Fill in all sections: description, expected/actual behavior, impact analysis, severity justification
6. Route appropriately:
   - S1/S2: Check DEV availability in current sprint plan, assign DEV directly, notify @co to create hotfix branch, notify @sm of sprint impact
   - S3/S4: Hand to @sm for estimation and sprint scheduling
7. Commit the report with `[scrum][PO]` prefix
