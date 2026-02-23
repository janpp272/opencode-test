# SPRINT-001-03

## Status: `completed`
## Duration: 1 week
## Start Date: 2026-03-08
## End Date: 2026-03-14

## Sprint Goal

Implement shooting mechanic with visual muzzle flash — completing the PI-001 prototype where the player can walk, look, and shoot.

**Sprint Goal Met**: ✅ Yes — all tickets done, EPIC-003 accepted by PO and integrated to main.

## Capacity

| Developer | Available Days | Story Points Capacity |
|-----------|---------------|----------------------|
| DEV | 5 | 13 |

**Total capacity**: 13 story points

## Tickets

| Ticket | Title | Points | Assigned To | Status | Dependencies |
|--------|-------|--------|------------|--------|-------------|
| TICKET-003-01 | ShootingState AppState with Muzzle Flash | 5 | DEV | `done` | TICKET-002-02 |
| TICKET-003-02 | Placeholder Shooting Sound Effect (P3) | 2 | DEV | `done` | TICKET-003-01 |

**Total committed**: 7 story points

## Epic Coverage

| Epic | Tickets in This Sprint | Epic Status After Sprint |
|------|----------------------|------------------------|
| EPIC-003 | All 2 (TICKET-003-01, 003-02) | `done` — PO accepted, integrated to main |

## Daily Progress

### Day 1 (2026-03-08)
- Sprint begins
- TICKET-003-01 moved to in_progress
- DEV created `ticket/EPIC-003-01` branch, implemented ShootingState with muzzle flash
- TICKET-003-01 submitted for review

### Day 2 (2026-03-09)
- CO reviewed and approved TICKET-003-01, merged to epic/EPIC-003
- TICKET-003-01 done (5 pts)
- TICKET-003-02 moved to in_progress
- DEV created `ticket/EPIC-003-02` branch, added placeholder sound effect

### Day 3 (2026-03-10)
- CO reviewed and approved TICKET-003-02, merged to epic/EPIC-003
- TICKET-003-02 done (2 pts)
- EPIC-003 submitted for PO acceptance
- PO accepted EPIC-003 (all 9 requirements met)
- CO integrated epic/EPIC-003 to game/main

### Day 4–5
- Sprint closed early — all work complete

## Blockers

| Blocker | Ticket | Raised By | Status |
|---------|--------|----------|--------|
| _None_ | — | — | — |

## Sprint Review

### Completed
- TICKET-003-01: ShootingState AppState with ParticleEmitter muzzle flash (5 pts)
- TICKET-003-02: Placeholder shooting sound effect with AudioNode (2 pts)
- EPIC-003: Shooting Mechanic (Visual Only) — all requirements met, PO accepted

### Not Completed
- _None — all committed work delivered_

### Velocity
- **Planned**: 7 points
- **Completed**: 7 points
- **Velocity**: 100%

## Retrospective

### What went well
- Clean sequential execution: TICKET-003-01 → review → merge → TICKET-003-02 → review → merge → PO acceptance → integration. No rework needed.
- ParticleEmitter approach worked as SA predicted — reusable, low overhead, extensible.
- P3 items (sound, cooldown) fit comfortably within sprint capacity.
- Both CO reviews approved with no findings — code quality stayed high.
- Zero blockers across all three sprints in PI-001.

### What could improve
- CO noted ShootingState owns its own input mapping (MAPPING_SHOOT) rather than centralizing in PlayerInputState. This is acceptable but worth a consistency discussion with SA for future epics with more input bindings.
- CO noted cleanup() doesn't explicitly stop AudioNode — acceptable for now but worth revisiting for dynamic state management.

### Action items
- Consider with SA whether to centralize all input mappings in PlayerInputState or keep them domain-scoped (deferred to next PI)
- Consider explicit AudioNode cleanup if dynamic AppState detachment is added (deferred)

## Sprint Learnings

### Estimation accuracy

- TICKET-003-01 estimated at 5 pts, completed smoothly — accurate estimate. The particle system had a small learning curve but SA guidance made it manageable.
- TICKET-003-02 estimated at 2 pts, completed quickly — accurate. Python3 WAV generation was trivial.

### Capacity & planning

- 7 of 13 points committed, 7 delivered. Sprint finished early. Could have committed more work if there were more tickets in the backlog. For PI-001, this was the right amount.

### Collaboration observations

- SA guidance at refinement (particle system, emitter reuse) paid off during implementation — no mid-ticket architectural questions.
- CO reviews continue to be fast and clean — no blocking feedback rounds.
- The two-ticket split (core flash + sound) allowed focused reviews.

### Ticket learnings review

| Ticket | Key Learning | Promote to KNOWLEDGE.md? |
|--------|-------------|-------------------------|
| TICKET-003-01 | jME ParticleEmitter: `setParticlesPerSec(0)` + `emitAllParticles()` for on-demand burst effects. Camera-following Node pattern for HUD-like 3D elements. | Yes — ParticleEmitter pattern, camera-following Node |
| TICKET-003-02 | jME AudioNode: `DataType.Buffer` for short sounds, `playInstance()` for overlapping playback. Python3 `wave` module for generating placeholder WAVs. | Yes — AudioNode pattern |

### Promoted to KNOWLEDGE.md

- jME ParticleEmitter on-demand burst pattern
- Camera-following Node pattern for 3D HUD elements
- jME AudioNode buffer vs. stream usage
- Python3 placeholder WAV generation

---

## Post-Sprint Hotfix: CR-001 (S1 Blocker)

**Date**: 2026-02-22 (post-PI-001 completion)

| Field | Detail |
|-------|--------|
| **CR** | CR-001 |
| **Severity** | S1 — Blocker |
| **Issue** | Game crashes on launch — `ShootingState` loads `Effects/Explosion/flash.png`, a jME asset not included in project dependencies |
| **Fix** | (Re-fix) Created a 1×1 white pixel texture programmatically, set via `mat.setTexture("Texture", tex)`. Original fix attempted `mat.setColor("Color", ...)` which `Particle.j3md` doesn't support. Also removed sprite sheet settings (`setImagesX/Y`). |
| **Sprint impact** | None — sprint was already completed. Hotfix performed post-PI-001. |
| **Integrated to main** | 2026-02-22 (initial: `806051f`, re-fix: `f2992ed`) |
| **CO review** | Approved (two rounds — initial fix + re-fix) |
| **PO verification** | Pending post-integration verification (S1 — within 4 hours) |

### SM Observations

- This bug originated from TICKET-003-01 (ShootingState implementation). The texture dependency was not caught during implementation, CO review, or PO acceptance.
- **Re-fix required**: The initial hotfix used `mat.setColor("Color", ...)` which is not a valid parameter for `Particle.j3md`. This crashed the game with a different error (`IllegalArgumentException`). A re-fix was needed to create a programmatic 1×1 white texture instead. This highlights the lack of compile-time checking for jME material parameter names.
- **Process gap identified**: No validation step exists to verify that all `loadTexture()`/`loadAsset()` calls reference assets available in the declared dependencies. This should be added as a CO review checklist item.
- **Additional process gap**: The initial fix was not verified via `./run.sh` before integration. Future hotfixes should include a mandatory launch verification step before CO merges.
- **Severity assessment**: S1 is correct — the game was completely unlaunchable with no workaround.
- **Time to resolution**: Same day — hotfix implemented, reviewed, re-fixed, and integrated within a single session.

---

**Managed by**: SM
