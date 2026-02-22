---
description: Check current project status across all workflows
agent: po
---

The stakeholder is requesting a project status update.

Provide a comprehensive status report by reading:

1. **Active Epics**: Read all files in `.scrum/epics/` and report their status (draft/refined/in-progress/review/accepted/rejected/done/cancelled)
2. **Current Sprint**: Read the latest sprint file in `.scrum/sprints/` and report:
   - Sprint goal
   - Ticket statuses (backlog/ready/in-progress/review/done)
   - Any blockers
   - Velocity/capacity
3. **Active CR/Bugs**: Read all files in `.scrum/cr-bugs/` and report open items with their severity and status
4. **Recent Reviews**: Check `.scrum/reviews/` for any pending or recently completed reviews
5. **Architecture Decisions**: Check `.scrum/architecture/DECISIONS.md` for recent decisions

Present the information clearly, organized by:
- What is completed since last update
- What is currently in progress
- What is blocked or at risk
- What is coming up next
