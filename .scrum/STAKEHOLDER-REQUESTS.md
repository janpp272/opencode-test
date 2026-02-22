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

## SR-001: First-Person Shooter Prototype — Player Movement and Shooting

**Date**: 2026-02-22
**Source**: Stakeholder (direct conversation)

> My goal is to program a first person shooter in the style of CSGO. Let's kick this off as small as possible, a player who can walk on a flat map and shoot. Nothing else needs to be added yet.

**Clarifications provided:**
- Java + whatever engine fits best (SA/PO discretion)
- True 3D first-person view, flat ground plane for now, more elements added later
- WASD + mouse look movement, constant speed, no jump/crouch/sprint yet
- Click to shoot: visual effect only (muzzle flash or similar), no hit detection, no projectiles
- No HUD, no UI — bare viewport
- Linux executable as the deliverable
- Placeholder visuals (colored boxes, flat colors, debug graphics)
- Everything else (hit detection, enemies, maps, UI, movement refinements) comes later
- Stakeholder wants epics split sensibly, not crammed into one
- Every sprint belongs to a PI; at the end of a PI the stakeholder expects a viable product with new features
- Stakeholder delegates all development decisions; only wants to be consulted if deviating from their stated preferences

**Epics created**: EPIC-001, EPIC-002, EPIC-003
