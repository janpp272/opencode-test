# TICKET-005-01: MapState with Ground Plane and Perimeter Walls

## Epic: EPIC-005
## Stakeholder Request: The player needs to walk around on a map with real obstacles — an outdoor map with buildings, kept small and simple with basic colored textures
## Status: `ready`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-002-02

## Traceability

- **Stakeholder request**: Outdoor map with buildings, walls, crates, ramps — small and expandable, basic colored textures (from EPIC-005 > Stakeholder Request)
- **Epic**: [EPIC-005](../../epics/EPIC-005.md)
- **Requirements addressed**: REQ-005-01, REQ-005-02, REQ-005-05, REQ-005-06, REQ-005-07, REQ-005-08
- **Branch**: `ticket/EPIC-005-01` from `epic/EPIC-005`

## Description

Create a new `MapState` AppState in the `com.fps.map` package to replace the existing `WorldState`. MapState provides the foundational map structure: a ground plane and perimeter walls that enclose a ~60×60 unit outdoor area. All static geometry gets `RigidBodyControl(0f)` for physics collision. The scene graph is organized with a modular Node hierarchy (`MapNode` containing child Nodes for ground, walls, etc.) per SA guidance.

This ticket also:
- Deletes `WorldState` and the `com.fps.world` package (replaced by MapState)
- Updates `Main.java` to register `MapState` instead of `WorldState`
- Defines a `SPAWN_POINT` constant that `PlayerControlState` reads
- Carries over basic lighting from WorldState (ambient + directional) so the map is visible during testing — final lighting tuning is TICKET-005-04
- Uses programmatic materials only (no `loadTexture()` / `loadModel()` calls — per KL-012 prevention)

## Acceptance Criteria

- [ ] **AC-01**: `MapState` class exists in `com.fps.map` package, extends `BaseAppState`, and is registered in `Main.simpleInitApp()` in place of `WorldState`
- [ ] **AC-02**: `WorldState` class and `com.fps.world` package are deleted
- [ ] **AC-03**: The game launches with the new map — a flat ground plane is visible and the player stands on it
- [ ] **AC-04**: Perimeter walls enclose the map area (~60×60 units); walking to any edge encounters a wall that stops the player
- [ ] **AC-05**: All map geometry (ground, walls) has `RigidBodyControl` with mass=0 added to the physics space — the player cannot walk through any surface (REQ-005-05)
- [ ] **AC-06**: All materials are programmatically created (`Unshaded.j3md` or similar) — no `loadTexture()` or `loadModel()` calls (REQ-005-06, KL-012)
- [ ] **AC-07**: The scene graph has distinct named Nodes for ground and perimeter walls; removing the wall Node does not crash the game (REQ-005-07)
- [ ] **AC-08**: `MapState` defines a `SPAWN_POINT` constant; `PlayerControlState` reads it and positions the player there on initialization (REQ-005-08)
- [ ] **AC-09**: Basic lighting (ambient + directional) is present so geometry is visible (carried over from WorldState; final tuning in TICKET-005-04)
- [ ] **AC-10**: The AppState registration order in `Main` is: `BulletAppState` → `MapState` → `PlayerInputState` → `PlayerControlState` → `ShootingState` (per ADR-004)
- [ ] **AC-11**: Structural tests verify: MapState class exists, extends BaseAppState, is in com.fps.map package, SPAWN_POINT constant exists, WorldState is deleted
- [ ] **AC-12**: DEV has run the application to verify: player spawns in enclosed area, walks on ground, collides with walls, shooting still works (per KL-015)

## Technical Notes

- `RigidBodyControl(0f)` — mass of 0 makes geometry static/immovable. The control auto-generates a `MeshCollisionShape` from the geometry mesh (ADR-004 Decision 6).
- Factory methods for geometry creation (e.g., `createGround()`, `createWall()`) keep the code modular and readable (SA guidance).
- Map dimensions: ~60×60 units for the ground plane. Perimeter walls should be tall enough that the player cannot jump over them (e.g., 5-8 units tall).
- `SPAWN_POINT` should be positioned in an open area, slightly above ground (Y offset ~1-2 units for gravity settling).
- Registration order update: `WorldState` → `MapState` in Main.java. The position in the registration order stays the same (after BulletAppState, before player states).
- Carry over the existing WorldState lighting (ambient + directional) to ensure the map is visible. TICKET-005-04 will refine lighting for the outdoor scene.
- Per KL-012: absolutely no `loadTexture()`, `loadModel()`, or `loadAsset()` calls referencing external files. Use `new Material(assetManager, "Common/MatDefs/Misc/Unshaded.j3md")` with `setColor("Color", ...)`.

## Dependencies

- TICKET-004-01 (BulletAppState must exist for RigidBodyControl to register with physics space)
- TICKET-004-02 (Player must have physics-based movement to verify ground/wall collision)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New package (com.fps.map), replacement of existing AppState (WorldState → MapState), physics collision integration
- **SA guidance**: MapState in com.fps.map replacing WorldState. Scene graph: MapNode → child Nodes (ground, walls, building, obstacles). RigidBodyControl(0f) for static geometry. Factory methods. SPAWN_POINT as public constant. Map ~60×60 units. All materials programmatic. See ADR-004 Decisions 4, 5, 6.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-005-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-005`
- **Ticket branch**: `ticket/EPIC-005-01`
- **Commit prefix**: `[TICKET-005-01]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Factory methods (`createGround()`, `createWall()`) kept the code clean and modular — easy to add walls with different dimensions
- Recursive `removePhysicsControls()` using `depthFirstTraversal` elegantly handles cleanup for any number of physics bodies without manual tracking
- Using `Unshaded.j3md` with `setColor("Color", ...)` is simpler than `Lighting.j3md` (no need for `UseMaterialColors`, `Diffuse`, `Ambient` boilerplate) and still looks fine for placeholder geometry
- Delegating SPAWN_POINT to MapState and having PlayerControlState reference it via `MapState.SPAWN_POINT` cleanly separates concerns — map defines where players spawn, player reads it

### What didn't work / surprised me

- Source-level tests checking for absence of `loadTexture`/`loadModel` also match Javadoc comments containing those words — had to reword comments to avoid false positives. Future source-level tests should consider using regex to match only actual code (not comments)
- Keeping `SPAWN_POINT` as a field in PlayerControlState (delegating to `MapState.SPAWN_POINT`) was necessary to avoid breaking existing tests that reflect on `PlayerControlState.SPAWN_POINT` — a pure removal would cascade test failures

### For future reference

- When writing source-level tests that assert `content.contains("someMethod")`, remember that Javadoc/comments are also part of the source string — use code-only patterns or regex if needed
- The `depthFirstTraversal` + `getControl(RigidBodyControl.class)` pattern is the cleanest way to remove all physics bodies from a Node hierarchy during cleanup
- Wall positioning formula: position at edge = `(0, height/2, ±groundHalfExtent)` for N/S, `(±groundHalfExtent, height/2, 0)` for E/W; half-extents swap the ground extent and wall thickness axes accordingly

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (MapState architecture, physics collision, modular scene graph — ADR-004)
