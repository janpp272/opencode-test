# Stakeholder Request Log

Every stakeholder request is recorded here **verbatim** with a unique identifier (`SR-NNN`).
This is the single source of truth for what the stakeholder asked for. Epics, tickets,
and all downstream artifacts reference these IDs for full traceability.

**Traceability chain:**
```
Stakeholder Request (SR-NNN) → Epic (EPIC-NNN) → Requirements (REQ-NNN-XX) → Ticket (TICKET-NNN-MM) → Test (@Requirement) → Commit
```

**Rules:**
1. Every stakeholder request gets an SR-NNN ID, even if it's a clarification or directive
2. Requests are recorded **verbatim** — PO's interpretation goes in the epic, not here
3. Cross-cutting directives (process, quality, testing) that don't map to a single epic are tagged `[cross-cutting]`
4. Each entry records which epics were created or affected as a result
5. This log is append-only — entries are never deleted or modified after creation

---
