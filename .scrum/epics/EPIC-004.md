# EPIC-004: Physics-Based Player Movement

## Status: `refined`

## Stakeholder Request

> The player needs to be able to walk around on a map with real obstacles. Gravity is important, please add it, and jumping feels like a natural extension to movement when adding gravity, go ahead and add that too. Our convention enforced by the SA is to always keep things as modular and expandable as possible.

## Epic Summary

Replace the current camera-only movement system with physics-based movement using jME's Bullet physics engine. The player will be grounded by gravity, blocked by walls and obstacles via collision detection, and able to jump. This is the foundational infrastructure that EPIC-005 (map geometry) builds on.

## Business Value

Physics-based movement is the prerequisite for any meaningful gameplay. Without collision and gravity, the player floats through walls and the map is purely decorative. This epic transforms the game from a camera demo into something that feels like a real FPS — the player walks on solid ground, bumps into walls, and can jump over obstacles. Every future gameplay mechanic (enemies, cover, verticality) depends on this foundation.

## Requirements

### Must Have (P1)

- [ ] **REQ-004-01**: Bullet physics engine integrated into the application via `BulletAppState`
  - **Test**: `BulletAppState` is registered in `Main.simpleInitApp()` before all other custom AppStates; `jme3-bullet` and `jme3-bullet-native` are declared as dependencies in `build.gradle.kts`
- [ ] **REQ-004-02**: Player uses `BetterCharacterControl` attached to a player `Node` for physics-driven movement
  - **Test**: `PlayerControlState` creates a `Node` with `BetterCharacterControl` attached; movement is driven via `setWalkDirection()` instead of direct camera manipulation
- [ ] **REQ-004-03**: Gravity — the player is pulled downward and comes to rest on solid surfaces
  - **Test**: When the game launches, the player falls from a slight height and lands on the ground plane; the player does not float or hover
- [ ] **REQ-004-04**: Collision detection — the player cannot walk through solid geometry (floor, walls, obstacles)
  - **Test**: Place a test wall in front of the player; walking into it stops the player rather than passing through
- [ ] **REQ-004-05**: Jump mechanic — pressing spacebar causes the player to jump
  - **Test**: Pressing spacebar while on the ground causes the player to rise and then fall back to the ground; pressing spacebar while airborne has no effect
- [ ] **REQ-004-06**: Camera follows the physics-driven player node at eye height
  - **Test**: The camera position tracks the player node's world translation plus an eye-height offset; mouse look (yaw/pitch) continues to work as before
- [ ] **REQ-004-07**: Existing shooting mechanic continues to work without modification
  - **Test**: Left-click still produces a muzzle flash particle effect and gunshot sound; `ShootingState.java` has zero code changes
- [ ] **REQ-004-08**: WASD movement works relative to the camera's facing direction (strafe/forward/back)
  - **Test**: Pressing W moves the player in the direction the camera is facing; A/D strafe left/right relative to the camera; S moves backward

### Should Have (P2)

- [ ] **REQ-004-09**: Player spawns at a configurable spawn point (position defined as a constant, easy to change)
  - **Test**: A `SPAWN_POINT` constant exists; changing it changes where the player appears on launch
- [ ] **REQ-004-10**: Physics parameters (gravity strength, jump force, player dimensions) are defined as named constants, not magic numbers
  - **Test**: Constants for gravity, jump force, capsule radius, capsule height, and mass exist in `PlayerControlState` or a shared location

### Could Have (P3)

- [ ] **REQ-004-11**: Basic physics debug visualization can be toggled (shows collision shapes as wireframes)
  - **Test**: Setting `bulletAppState.setDebugEnabled(true)` renders collision shape outlines

### Won't Have (this iteration)

- Dynamic physics objects (crates the player can push) — future PI
- Player crouching or sprinting — future PI
- Fall damage — future PI
- Physics-based projectiles (bullets as physics objects) — future PI; current shooting is visual-only

## Scope Boundaries

### In Scope

- Bullet physics engine integration (`BulletAppState`, dependencies)
- `BetterCharacterControl` for player movement
- Gravity and ground collision
- Jump mechanic (spacebar)
- Refactoring `PlayerControlState` from camera-only to physics-driven
- Adding `MAPPING_JUMP` to `PlayerInputState`
- Camera-follows-player-node pattern
- A minimal test surface for physics verification (the existing flat ground plane + at least one test wall for collision testing)
- Updating `Main.java` registration order to include `BulletAppState` first

### Out of Scope

- Map geometry, buildings, obstacles (EPIC-005)
- New packages beyond what SA recommends
- Physics for non-player objects
- Multiplayer physics synchronization
- Sound effects for jumping/landing

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-001/002/003 (PI-001) | blocks this epic | Existing movement system, AppState architecture, shooting mechanic must exist | resolved |
| EPIC-005 | blocked by this epic | Map geometry requires physics collision to be meaningful | pending |

### External Dependencies

- `org.jmonkeyengine:jme3-bullet:3.6.1-stable` — jME Bullet physics Java API
- `org.jmonkeyengine:jme3-bullet-native:3.6.1-stable` — platform-specific native Bullet library

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends `BetterCharacterControl` over `CharacterControl` for reliable ground detection, built-in gravity handling, and community best practices. See SA Consultation Record.
- Registration order in `Main` must be: `BulletAppState` → map/world state → player states → `ShootingState`
- `ShootingState` should survive unchanged — it follows the camera, which now follows the player node. This validates KL-010 (AppState decoupling).
- The existing `WorldState` flat plane is sufficient as a test surface for this epic. EPIC-005 replaces it with a full map.
- SA will create ADR-004 documenting the Bullet physics integration decision.

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New capability (physics engine integration), new library (`jme3-bullet`), fundamental change to player movement paradigm
- **SA assessment**: Feasible and well-scoped. SA recommends: (1) `BetterCharacterControl` over `CharacterControl` for FPS; (2) use `BulletAppState` directly, do not wrap; (3) register `BulletAppState` first in `Main`; (4) physics is cross-cutting — no `com.fps.physics` package needed, each domain owns its physics integration; (5) capsule collision shape for player via `BetterCharacterControl`; (6) `ShootingState` should be unchanged; (7) continue structural/reflective tests, runtime verification mandatory. SA will create ADR-004.
- **Resulting changes**: Added REQ-004-10 (named constants for physics parameters) based on SA guidance on tunable parameters. Adopted `BetterCharacterControl` as explicit requirement (REQ-004-02) per SA recommendation.

## PO Acceptance Record

- **Accepted / Rejected**: _pending_
- **If rejected**: _N/A_
- **Rejection cycle count**: 0

## Learnings

### Requirements insights

- _To be filled after epic completion_

### Scoping insights

- _To be filled after epic completion_

### Stakeholder communication

- _To be filled after epic completion_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (physics integration feasibility, architecture, package structure)
