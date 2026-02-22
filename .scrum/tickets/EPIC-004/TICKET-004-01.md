# TICKET-004-01: Bullet Physics Dependencies and BulletAppState Registration

## Epic: EPIC-004
## Stakeholder Request: The player needs physics-based movement with gravity, collision, and jumping on a map with real obstacles
## Status: `backlog`
## Story Points: 3
## Assigned To: unassigned
## Sprint: SPRINT-004

## Traceability

- **Stakeholder request**: Physics-based movement with gravity, collision, jumping, and real obstacles (from EPIC-004 > Stakeholder Request)
- **Epic**: [EPIC-004](../../epics/EPIC-004.md)
- **Requirements addressed**: REQ-004-01, REQ-004-11
- **Branch**: `ticket/EPIC-004-01` from `epic/EPIC-004`

## Description

Add the Bullet physics engine dependencies to the project and register `BulletAppState` as the first AppState in `Main.simpleInitApp()`. This establishes the physics simulation infrastructure that all subsequent physics tickets depend on — no physics body can be added to the physics space until `BulletAppState` exists and is initialized. Also includes the P3 debug visualization toggle (REQ-004-11) since it's trivially enabled via `bulletAppState.setDebugEnabled(true)` and is most useful during initial physics integration.

The AppState registration order in Main must be updated to: `BulletAppState` → `WorldState` → `PlayerInputState` → `PlayerControlState` → `ShootingState` (per ADR-004). Note: `WorldState` remains for now — it will be replaced by `MapState` in EPIC-005.

## Acceptance Criteria

- [ ] **AC-01**: `game/build.gradle.kts` declares `org.jmonkeyengine:jme3-bullet:3.6.1-stable` and `org.jmonkeyengine:jme3-bullet-native:3.6.1-stable` as dependencies
- [ ] **AC-02**: `BulletAppState` is instantiated and registered in `Main.simpleInitApp()` before all other custom AppStates
- [ ] **AC-03**: The AppState registration order in `Main.simpleInitApp()` is: `BulletAppState` → `WorldState` → `PlayerInputState` → `PlayerControlState` → `ShootingState`
- [ ] **AC-04**: `./gradlew build` completes successfully with the new dependencies
- [ ] **AC-05**: The game launches without errors — the existing flat ground plane, WASD movement, mouse look, and shooting all continue to work
- [ ] **AC-06**: Setting `bulletAppState.setDebugEnabled(true)` renders collision shape wireframes (REQ-004-11)
- [ ] **AC-07**: Structural tests verify: `jme3-bullet` and `jme3-bullet-native` are declared in build.gradle.kts; `BulletAppState` is registered in Main
- [ ] **AC-08**: DEV has run the application (not just tests) to verify AC-05 and AC-06 (per KL-015)

## Technical Notes

- jME Bullet artifacts: `org.jmonkeyengine:jme3-bullet:3.6.1-stable` (Java API) and `org.jmonkeyengine:jme3-bullet-native:3.6.1-stable` (native Bullet library via JNI)
- `BulletAppState` manages the `PhysicsSpace`, per-frame stepping, and debug rendering. Use it directly — do NOT wrap it in a custom PhysicsState (ADR-004 Decision 3)
- Registration order matters: physics space must exist before any AppState attempts to add physics controls to it
- Debug visualization: `bulletAppState.setDebugEnabled(true)` — can be left disabled by default but should be accessible. Consider a boolean constant for easy toggling.
- No physics bodies are added in this ticket — that is TICKET-004-02 (player) and TICKET-005-01 (map)

## Dependencies

- None — EPIC-001 through EPIC-003 are resolved (PI-001 complete)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New library integration (jme3-bullet), foundational physics infrastructure
- **SA guidance**: Use standard jme3-bullet (not Minie). Register BulletAppState first in Main. Use directly without wrapping. Registration order: BulletAppState → WorldState → PlayerInputState → PlayerControlState → ShootingState. WorldState stays for now; MapState replaces it in EPIC-005. See ADR-004.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-004-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-004`
- **Ticket branch**: `ticket/EPIC-004-01`
- **Commit prefix**: `[TICKET-004-01]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- _To be filled after implementation_

### What didn't work / surprised me

- _To be filled after implementation_

### For future reference

- _To be filled after implementation_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (Bullet physics integration strategy — ADR-004)
