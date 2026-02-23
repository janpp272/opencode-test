# EPIC-005: Playable Map with Obstacles

## Status: `done`

## Stakeholder Request

> The player needs to be able to walk around on a map with real obstacles. More of an outdoor map that contains buildings. Let's keep the space rather small and limited for now, we can always expand later. Let's keep it simple for now and stick with basic colored textures, since this is still a very early prototype. Obstacles: walls, crates/boxes, ramps/stairs — with a combination of those we can build a pretty playable map. Our convention enforced by the SA is to always keep things as modular and expandable as possible.

## Epic Summary

Replace the placeholder flat ground plane with a small, enclosed outdoor map containing a building, walls, crates, and ramps. The map uses physics-enabled collision geometry (from EPIC-004) so the player interacts with all surfaces. The architecture is modular — individual map elements can be added, removed, or rearranged without structural changes.

## Business Value

A real map transforms the experience from "walking on a grey plane" to "exploring a space." Obstacles create navigation challenges, cover positions, and elevation changes — the building blocks of FPS level design. The modular architecture ensures the map can grow organically across future PIs without rewrites, supporting the stakeholder's explicit "we can always expand later" approach.

## Requirements

### Must Have (P1)

- [x] **REQ-005-01**: New `MapState` AppState in package `com.fps.map` replaces `WorldState`
  - **Test**: `MapState` class exists, extends `BaseAppState`, is registered in `Main`; `WorldState` is deleted; game launches with the new map
- [x] **REQ-005-02**: Small enclosed outdoor map with a ground plane and perimeter walls
  - **Test**: The player spawns inside a walled area; walking to any edge encounters a wall; the ground is solid and extends to all perimeter walls
- [x] **REQ-005-03**: At least one building the player can enter through a doorway
  - **Test**: A building with walls, a floor, a roof, and at least one doorway exists on the map; the player can walk through the doorway into the interior and back out
- [x] **REQ-005-04**: Obstacle variety — walls, crates/boxes, and at least one ramp or staircase
  - **Test**: At least one freestanding wall (partial cover), at least two crates/boxes of varying size, and at least one ramp or staircase exist on the map; the player can walk up the ramp/stairs to reach a higher elevation
- [x] **REQ-005-05**: All map geometry has physics collision — the player cannot walk through any surface
  - **Test**: Every map element (ground, walls, buildings, crates, ramps) has a `RigidBodyControl` with mass=0 added to the physics space; the player collides with all of them
- [x] **REQ-005-06**: Simple colored/textured materials — prototype visuals, no external art assets
  - **Test**: All geometry uses programmatically created materials (colored `Unshaded.j3md` or similar); no `loadTexture()` or `loadModel()` calls referencing external files
- [x] **REQ-005-07**: Modular map architecture — map elements are organized as separate Nodes, easy to add/remove/rearrange
  - **Test**: The scene graph has distinct named Nodes for ground, perimeter walls, the building, and obstacles; removing any Node (other than ground) does not crash the game
- [x] **REQ-005-08**: Player spawn point is defined on the map and the player spawns there
  - **Test**: `MapState` defines a `SPAWN_POINT` constant; `PlayerControlState` reads it and positions the player there on initialization

### Should Have (P2)

- [x] **REQ-005-09**: Ambient and directional lighting appropriate for an outdoor scene
  - **Test**: The map has at least one directional light (sunlight) and one ambient light; geometry casts and receives visible shadows or at minimum has depth-distinguishable lighting
- [x] **REQ-005-10**: Map elements use distinct colors to be visually distinguishable (e.g., grey ground, brown crates, beige walls, dark roof)
  - **Test**: Different element types are visually distinguishable by color when viewing the map in-game

### Could Have (P3)

- [ ] **REQ-005-11**: Basic shadows from directional light to add visual depth — **deferred** (P3, not implemented this iteration)
  - **Test**: Enabling shadow rendering produces visible shadows on the ground from buildings and obstacles

### Won't Have (this iteration)

- Textured surfaces (image-based textures on geometry) — future PI when art pipeline is established
- Destructible objects — future PI
- Multiple buildings or multi-story structures — can be added by extending the modular map
- AI navigation mesh (navmesh) — future PI when enemies are added
- Weather, skybox, or environmental effects — future PI
- Map loading from external files (`.j3o` scenes) — future PI; geometry is code-defined for now

## Scope Boundaries

### In Scope

- New `MapState` class in `com.fps.map` package
- Deletion of `WorldState` (replaced by `MapState`)
- Ground plane with physics body
- Perimeter walls enclosing the map
- One enterable building (walls, floor, roof, doorway)
- Freestanding obstacles: walls, crates, ramp/stairs
- Physics `RigidBodyControl` (mass=0) on all static geometry
- Programmatic materials (colored, no external textures)
- Scene graph organized by logical Node groups
- Spawn point constant
- Lighting setup (ambient + directional)
- Updating `Main.java` to register `MapState` instead of `WorldState`

### Out of Scope

- Physics engine integration (EPIC-004)
- Player movement mechanics (EPIC-004)
- Shooting mechanics (unchanged from PI-001)
- Art assets, textures, or 3D models
- Dynamic/moveable objects
- Multiple maps or map selection

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-004 | blocks this epic | Physics engine must be integrated; `BulletAppState` and `PhysicsSpace` must exist for map collision bodies to work | resolved |
| EPIC-001/002/003 (PI-001) | blocks this epic | Core application, player states, shooting — must exist | resolved |

### External Dependencies

- None beyond what EPIC-004 introduces (Bullet physics dependencies)

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends the scene graph structure: `MapNode` containing child Nodes for ground, perimeter walls, building(s), and obstacles. Each logical group is a separate Node for modularity.
- All static geometry uses `RigidBodyControl` with `mass = 0` (Bullet convention for immovable objects). Auto-generated `MeshCollisionShape` from geometry mesh is sufficient for current scale.
- SA recommends map dimensions of ~60×60 units, building ~10×8 units, doorways ≥1.2m wide × 2.2m tall relative to player capsule (0.8m wide × 1.8m tall).
- No `loadTexture()` or `loadModel()` calls — all materials are programmatic. This avoids the class of bug that caused CR-001 (KL-012).
- Factory methods for geometry creation (e.g., `createGround()`, `createBuilding()`, `createCrate()`) keep the code modular and readable.
- `SPAWN_POINT` should be positioned in an open area, slightly above ground (Y offset for gravity settling).

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New capability (map/level design architecture), new package (`com.fps.map`), replacement of existing AppState (`WorldState` → `MapState`)
- **SA assessment**: Feasible and well-scoped. SA recommends: (1) new `MapState` in `com.fps.map` replacing `WorldState` — "Map" is more precise than "World"; (2) scene graph organized by logical Node groups (ground, walls, building, obstacles); (3) static geometry uses `RigidBodyControl(0f)` with auto-generated `MeshCollisionShape`; (4) factory methods for geometry creation; (5) `SPAWN_POINT` as a public constant in `MapState`; (6) map dimensions ~60×60 units for a small intimate map; (7) all materials programmatic — no external assets.
- **Resulting changes**: Added REQ-005-06 explicitly requiring no `loadTexture()`/`loadModel()` calls (prevention of CR-001 class of bugs per SA and KL-012). Added REQ-005-07 explicitly requiring modular Node structure per SA guidance.

## PO Acceptance Record

- **Accepted / Rejected**: Accepted
- **Date**: 2026-02-23
- **Notes**: All 10 implemented requirements verified against source code. 8/8 P1 (Must Have) fully met, 2/2 P2 (Should Have) fully met. P3 REQ-005-11 (shadows) explicitly deferred — not required for acceptance. MapState correctly replaces WorldState, all map geometry has physics collision, modular Node architecture with factory methods, programmatic materials using `Lighting.j3md`, proper spawn point integration with PlayerControlState, and outdoor lighting (ambient + directional). Awaiting CO integration to `game/main` for status transition to `done`.
- **If rejected**: _N/A_
- **Rejection cycle count**: 0

## Learnings

### Requirements insights

- REQ-005-06 explicitly prohibiting `loadTexture()`/`loadModel()` was a proactive requirement derived from CR-001 lessons (KL-012). This prevention-oriented requirement proved valuable — DEV used programmatic `Lighting.j3md` materials throughout, completely avoiding the asset-loading class of bug.
- REQ-005-07 (modular Node architecture) was well-specified. The resulting scene graph has clearly named Nodes (Ground, PerimeterWalls, Building, Obstacles) that can be independently added/removed. This requirement will make future map expansion trivial.
- REQ-005-11 (shadows) was correctly prioritized as P3 (Could Have). Shadows add visual polish but aren't essential for the prototype. Deferring was the right call — it avoids complexity without impacting gameplay.

### Scoping insights

- Four tickets across two sprints (5 + 3 + 3 + 2 pts = 13 pts total) was a good decomposition. The first ticket (MapState foundation with ground + perimeter walls) bridged the EPIC-004→005 transition in SPRINT-002-02, while the remaining three tickets filled SPRINT-002-03.
- The spawn point integration between MapState (defines `SPAWN_POINT`) and PlayerControlState (reads it) was a clean cross-package interface. SA's guidance to make it a public constant was pragmatic.

### Stakeholder communication

- The stakeholder's "keep it simple, basic colored textures" directive was well-captured in REQ-005-06. Using `Lighting.j3md` instead of `Unshaded.j3md` was a good DEV decision that delivers better visual quality while still meeting the "simple prototype" intent.

### Promoted to KNOWLEDGE.md

- KL-019: `depthFirstTraversal` for physics cleanup in AppState.cleanup()
- KL-020: `Lighting.j3md` requires `UseMaterialColors`, `Diffuse`, and `Ambient` parameters

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (map architecture, modularity, collision shapes, package structure)
