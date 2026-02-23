# Product Increment (PI) Framework

## Overview

This project uses a **lightweight Product Increment (PI) cadence** layered on top of
the existing Scrum process. PIs group 3-4 sprints into release milestones where the
game gains a demonstrable new capability.

This is not full SAFe — we have one developer, not a release train. PIs serve as
**planning horizons** and **integration milestones** for a product where individual
sprints rarely produce a meaningful standalone increment.

## Why PIs?

In game development, individual features are interdependent:
- Player movement is meaningless without a world to move in
- Shooting is meaningless without a player and something to shoot at
- Physics is meaningless without objects that can collide

Forcing "potentially releasable" at the end of every 1-week sprint creates artificial
pressure and doesn't reflect reality. PIs acknowledge that a **coherent game state**
emerges only after several related epics are complete.

## Structure

```
PI (3-4 sprints)
├── Sprint 1
│   ├── Epic A (tickets)
│   └── Epic B (tickets)
├── Sprint 2
│   ├── Epic B continued (tickets)
│   └── Epic C (tickets)
├── Sprint 3
│   └── Epic C continued (tickets)
└── PI Review (stakeholder demo + PO acceptance)
```

### Key Concepts

| Concept | Definition |
|---------|-----------|
| **PI Goal** | One sentence describing the runnable game state at PI end |
| **PI Acceptance Criteria** | Testable conditions for the integrated product (end-to-end) |
| **PI Review** | Stakeholder demo at the end of the PI — the real "does this work?" moment |
| **Sprint Review** | Internal team checkpoint — progress tracking, not stakeholder demo |

## Relationship to Existing Scrum

| Artifact | Unchanged? | Notes |
|----------|-----------|-------|
| Sprints (1 week) | ✅ Yes | Sprint cadence, planning, retro unchanged |
| Sprint Reviews | ⚠️ Modified | Internal team checkpoint, not stakeholder demo |
| Sprint Retros | ✅ Yes | Continue as-is — process improvement every sprint |
| Epics | ✅ Yes | Epics still have requirements, acceptance, etc. |
| Tickets | ✅ Yes | Tickets still estimated, assigned, reviewed |
| PI Review | 🆕 New | Stakeholder demo every 3-4 sprints |
| PI Planning | 🆕 New | High-level epic-to-sprint mapping at PI start |
| PI Acceptance | 🆕 New | PO validates the integrated product against PI criteria |

## Process

### PI Planning (PO + SM + SA)

1. PO defines the PI Goal and PI Acceptance Criteria
2. SA confirms architectural feasibility and identifies subsystems activated
3. SM maps epics to sprints within the PI based on dependencies and capacity
4. PO creates the PI document in `.scrum/pis/PI-NNN.md`

### During the PI

- Sprints execute normally (planning → implementation → review → retro)
- PO performs **epic-level acceptance** as epics complete (unchanged)
- Features can span multiple sprints — no pressure to finish in one sprint
- SM tracks velocity and adjusts sprint plans within the PI

### PI Review (end of PI)

1. SM coordinates the PI Review
2. The team demonstrates the integrated product to the stakeholder
3. PO validates all PI Acceptance Criteria
4. PO marks the PI as `completed` or documents what's missing
5. Learnings are captured at the PI level and promoted to KNOWLEDGE.md

### Cross-PI Features

If a feature is too large for one PI:
1. PO scopes the feature into PI-sized increments (each PI delivers partial but coherent value)
2. Cross-PI dependencies are documented in both PI documents
3. The feature's epic(s) may span PIs, with sprint-level ticket tracking continuing normally

## Sprint Naming Convention

Sprints use **PI-scoped sequential naming**:

```
SPRINT-<PI_NUMBER>-<SEQUENTIAL>
```

| Component | Meaning | Format |
|-----------|---------|--------|
| `PI_NUMBER` | Which PI this sprint belongs to | Zero-padded 3-digit (e.g., `001`, `002`) |
| `SEQUENTIAL` | Sprint sequence within the PI | Zero-padded 2-digit (e.g., `01`, `02`, `03`) |

**Examples**:

| Sprint | Meaning |
|--------|---------|
| `SPRINT-001-01` | PI-001, Sprint 1 |
| `SPRINT-001-02` | PI-001, Sprint 2 |
| `SPRINT-001-03` | PI-001, Sprint 3 |
| `SPRINT-002-01` | PI-002, Sprint 1 |
| `SPRINT-002-02` | PI-002, Sprint 2 |

**Rationale**: Global sequential sprint numbers (SPRINT-001, SPRINT-002, ...) lose
context about which PI they belong to. PI-scoped naming makes the relationship
immediately obvious — you can tell which PI a sprint belongs to from its name alone.

**File naming**: Sprint files follow the same convention:
`.scrum/sprints/SPRINT-<PI>-<SEQ>.md`

## File Organization

```
.scrum/
  pis/
    PI-OVERVIEW.md       # High-level index of all PIs
    PI-001.md            # Individual PI documents
    PI-002.md
  templates/
    pi.md                # PI template (PO uses this)
  PI-FRAMEWORK.md        # This file
```

## Status Model

```
planning --(PO/SM)--> active --(PO)--> completed
```

- `planning`: PI is being planned, epics and sprints being mapped
- `active`: At least one sprint in the PI has started
- `completed`: PI Review done, PO has accepted (or documented gaps)

## Ownership

- **PO** owns PI documents (creates, updates, accepts)
- **SM** contributes sprint-to-epic mapping and capacity planning
- **SA** validates architectural alignment at PI planning

---

**Created by**: PO
**Date**: 2026-02-27
**Consulted**: SA (architectural alignment of PI boundaries with subsystem boundaries)
