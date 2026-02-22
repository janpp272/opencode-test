# EPIC-003: Shooting Mechanic (Visual Only)

## Status: `done`

<!-- Valid statuses: draft | refined | in-progress | review | accepted | rejected | done | cancelled -->

## Stakeholder Request

> My goal is to program a first person shooter in the style of CSGO. Let's kick this off as small as possible, a player who can walk on a flat map and shoot. Nothing else needs to be added yet.
>
> — SR-001

## Epic Summary

Add a click-to-shoot mechanic with visual feedback only. Left mouse button triggers a visual effect (particle-based muzzle flash) at the player's position. No hit detection, no projectiles, no ammo tracking — this epic proves the shooting interaction works and provides the foundation for future weapon mechanics.

## Business Value

Shooting is half of the core FPS loop (move + shoot). Even without hit detection, this epic validates that the input-to-visual-feedback pipeline works and gives the stakeholder a tangible sense of the game's identity as a shooter. It also establishes the weapon/shooting architecture that future epics (hit detection, weapon switching, ammo) will build on.

## Requirements

### Must Have (P1)

- [x] **REQ-003-01**: Left mouse button click triggers a shooting action
  - **Test**: Launch the application, click left mouse button — a visual effect occurs. Not clicking produces no effect.
- [x] **REQ-003-02**: A visible muzzle flash effect appears at the player's view position when shooting, using jME's `ParticleEmitter`
  - **Test**: Click left mouse button — a brief bright flash or burst of particles is visible in the viewport, originating from approximately where a weapon would be held
- [x] **REQ-003-03**: The muzzle flash effect is brief (less than 0.5 seconds) and does not persist or accumulate
  - **Test**: Click rapidly — each click produces a distinct flash that disappears quickly. No visual artifacts remain after the effect ends.
- [x] **REQ-003-04**: The shooting input uses jME's named mapping system (consistent with EPIC-002's input approach)
  - **Test**: Code review — shooting is bound via `InputManager.addMapping` with a named constant, not a raw mouse button check
- [x] **REQ-003-05**: The shooting mechanic is implemented as its own `BaseAppState` (`ShootingState` or equivalent), separate from movement and world states
  - **Test**: Code review — shooting logic is in its own AppState, not mixed into player movement or world code

### Should Have (P2)

- [x] **REQ-003-06**: The muzzle flash position is attached to the camera's forward direction so it appears in front of the player regardless of where they are looking
  - **Test**: Look in different directions, shoot — the flash always appears in front of the player's view, not at a fixed world position
- [x] **REQ-003-07**: The particle emitter is reused (not recreated on every click) to avoid object allocation during gameplay
  - **Test**: Code review — the `ParticleEmitter` is created once and re-triggered on each shot, not instantiated per click

### Could Have (P3)

- [x] **REQ-003-08**: A placeholder shooting sound effect plays when firing (jME's audio system)
  - **Test**: Click left mouse button — a sound plays
- [x] **REQ-003-09**: A cooldown prevents firing faster than a reasonable rate (e.g., max 10 shots per second)
  - **Test**: Click as fast as possible — effects do not trigger more than ~10 times per second

### Won't Have (this iteration)

- Hit detection (hitscan or projectile) — deferred to a future epic
- Projectile visuals (bullet tracers, etc.) — deferred
- Ammo count or reloading — deferred
- Weapon model visible on screen — deferred
- Multiple weapons or weapon switching — deferred
- Crosshair or any HUD — deferred per stakeholder
- Damage, health, or any gameplay consequences of shooting — deferred

## Scope Boundaries

### In Scope

- Left mouse button input binding for shooting
- Particle-based muzzle flash effect
- ShootingState AppState
- Effect positioned relative to camera

### Out of Scope

- Anything that happens after the bullet "leaves" — no raycasting, no collision, no impact
- Any weapon visuals beyond the muzzle flash
- Any UI/HUD
- Any sound (unless P3 is reached)
- Any game state changes from shooting (health, score, etc.)

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-001 | blocks this epic | Requires application shell and jME lifecycle | pending |
| EPIC-002 | blocks this epic | Requires first-person camera, input system, and scene graph. Muzzle flash attaches to camera position/direction. | pending |

### External Dependencies

- jMonkeyEngine particle system (included in jME core, no additional dependency)

## Open Questions

- None

## Notes

- SA recommends using jME's `ParticleEmitter` for the muzzle flash — it is the most extensible approach (reusable for bullet impacts, explosions in future epics)
- This is the smallest possible shooting epic — it intentionally has no gameplay consequences
- SM should note that this epic is small and may fit alongside other work in a sprint if capacity allows
- The particle emitter should be attached to a node that follows the camera, not to a fixed world position

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New capability (shooting mechanic, particle system usage)
- **SA assessment**: Use jME's `ParticleEmitter` for muzzle flash. Implement as a `BaseAppState` (`ShootingState`). Reuse the emitter instance rather than creating per click. Attach to a camera-following node. This approach is extensible for future weapon effects (impacts, tracers, explosions). Architecturally trivial in jME.
- **Resulting changes**: Added REQ-003-05 (separate AppState) and REQ-003-07 (emitter reuse) per SA recommendation. Specified `ParticleEmitter` in REQ-003-02 per SA guidance.
- **If not consulted, justification**: N/A — consultation was mandatory and completed

## PO Acceptance Record

- **Accepted / Rejected**: Accepted
- **If rejected**: _N/A_
- **Rejection cycle count**: 0

## Learnings

### Requirements insights

- All 9 requirements (P1-P3) were met. The P3 items (sound, cooldown) turned out to be trivially implementable alongside the core P1/P2 work — no capacity trade-off needed.
- The "separate AppState" requirement (REQ-003-05) was correctly mandated by SA — it kept ShootingState fully decoupled from movement/world code.

### Scoping insights

- The split into 2 tickets (core flash + sound) was appropriate. TICKET-003-01 was a true 5-pointer with particle system learning curve. TICKET-003-02 was a clean 2-pointer that integrated smoothly on top.
- The "no hit detection" scope boundary was critical for keeping this epic small. Without it, this would have been a 13+ point epic.

### Stakeholder communication

- The stakeholder requested "walk and shoot" — with EPIC-001 + EPIC-002 + EPIC-003 all done, the PI-001 prototype delivers exactly that.

### Promoted to KNOWLEDGE.md

- _None yet_

---

**Created by**: PO
**Date**: 2026-02-22
**Consulted**: SA (particle system approach, AppState architecture — see ADR-002)
