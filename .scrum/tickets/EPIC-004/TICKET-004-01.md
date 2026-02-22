# TICKET-004-01: Bullet Physics Dependencies and BulletAppState Registration

## Epic: EPIC-004
## Stakeholder Request: The player needs physics-based movement with gravity, collision, and jumping on a map with real obstacles
## Status: `review`
## Story Points: 3
## Assigned To: DEV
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

- [x] **AC-01**: `game/build.gradle.kts` declares `org.jmonkeyengine:jme3-jbullet:3.6.1-stable` as dependency (see Learnings: `jme3-bullet`/`jme3-bullet-native` were discontinued after 3.3.2; `jme3-jbullet` is the maintained equivalent providing the same `BulletAppState` API)
- [x] **AC-02**: `BulletAppState` is instantiated and registered in `Main.simpleInitApp()` before all other custom AppStates
- [x] **AC-03**: The AppState registration order in `Main.simpleInitApp()` is: `BulletAppState` → `WorldState` → `PlayerInputState` → `PlayerControlState` → `ShootingState`
- [x] **AC-04**: `./gradlew build` completes successfully with the new dependencies
- [x] **AC-05**: The game launches without errors — the existing flat ground plane, WASD movement, mouse look, and shooting all continue to work
- [x] **AC-06**: Setting `bulletAppState.setDebugEnabled(true)` renders collision shape wireframes (REQ-004-11) — debug enabled via `PHYSICS_DEBUG` constant; no wireframes visible yet because no physics bodies exist (expected per ticket scope)
- [x] **AC-07**: Structural tests verify: `jme3-jbullet` is declared in build.gradle.kts; `BulletAppState` is on classpath, imported in Main.java, registered first, and registration order is correct; `PHYSICS_DEBUG` constant exists
- [x] **AC-08**: DEV has run the application (not just tests) to verify AC-05 and AC-06 (per KL-015)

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
- **SA consulted during implementation**: No — no architectural questions arose. The only deviation from the ticket was using `jme3-jbullet` instead of `jme3-bullet`+`jme3-bullet-native` (the latter artifacts don't exist for jME 3.6.1). This is a dependency name change, not an architectural decision — `jme3-jbullet` provides the identical `BulletAppState` API.

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing (64 total tests across 5 test classes, 0 failures)
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-004-01]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in (see guidance below)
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

- BulletAppState integration was straightforward — instantiate, configure debug, attach. Zero boilerplate beyond what the ticket described.
- Structural/reflective test pattern (KL-005) continues to work well for physics infrastructure verification. Source-file-based tests that check registration order and imports provide strong regression protection without requiring a display context.
- The `PHYSICS_DEBUG` constant pattern makes debug toggling trivial — a single boolean flip.

### What didn't work / surprised me

- **`jme3-bullet` and `jme3-bullet-native` artifacts do not exist for jME 3.6.1-stable.** These native Bullet artifacts were discontinued after jME 3.3.2-stable. Starting from jME 3.4+, the maintained Bullet physics module is `jme3-jbullet` (a pure-Java implementation via Stephen Gold's jBullet library). It provides the identical `com.jme3.bullet.BulletAppState` API — no code changes needed, only the dependency artifact name differs. The ticket and ADR-004 specified `jme3-bullet` + `jme3-bullet-native`, which was incorrect for the 3.6.1-stable version. Used `jme3-jbullet:3.6.1-stable` instead.

### For future reference

- **For jME 3.4+ projects, use `jme3-jbullet` (not `jme3-bullet` + `jme3-bullet-native`) for Bullet physics.** The API is identical (`BulletAppState`, `PhysicsSpace`, `BetterCharacterControl`, `RigidBodyControl` all live in `com.jme3.bullet.*`), but the underlying implementation is pure Java rather than JNI/native. This should be noted in ADR-004 and KNOWLEDGE.md.
- Debug visualization with no physics bodies shows nothing — this is correct behavior. Wireframes will appear once `RigidBodyControl` / `BetterCharacterControl` are added in TICKET-004-02 and TICKET-005-01.

### Promoted to KNOWLEDGE.md

- _Recommend promoting the jme3-jbullet finding as a new KL entry — it will affect all future Bullet-related tickets._

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (Bullet physics integration strategy — ADR-004)
