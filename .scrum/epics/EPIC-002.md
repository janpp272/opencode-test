# EPIC-002: 3D World & First-Person Camera with Player Movement

## Status: `in-progress`

<!-- Valid statuses: draft | refined | in-progress | review | accepted | rejected | done | cancelled -->

## Stakeholder Request

> My goal is to program a first person shooter in the style of CSGO. Let's kick this off as small as possible, a player who can walk on a flat map and shoot. Nothing else needs to be added yet.
>
> — SR-001

## Epic Summary

Add a visible 3D world (flat ground plane with placeholder visuals), a first-person camera controlled by the mouse, and WASD player movement at constant speed. After this epic, the player can walk around and look around in a 3D environment — the core FPS navigation experience.

## Business Value

This epic delivers the fundamental FPS interaction model: being in a 3D space and moving through it. Without movement and a camera, there is no game. This is the core loop on which all future gameplay (shooting, enemies, maps) is built.

## Requirements

### Must Have (P1)

- [ ] **REQ-002-01**: A flat ground plane is rendered in the 3D viewport using placeholder visuals (solid color or basic texture)
  - **Test**: Launch the application — a visible flat surface is rendered that the player stands on
- [ ] **REQ-002-02**: The ground plane is large enough to walk around on without immediately reaching an edge (minimum 100x100 units)
  - **Test**: Walk in any direction for at least 10 seconds at normal speed without falling off or reaching a boundary
- [ ] **REQ-002-03**: A first-person camera is positioned at eye height above the ground plane
  - **Test**: The viewport shows a first-person perspective looking across the ground plane, not top-down or third-person
- [ ] **REQ-002-04**: Mouse movement controls camera look direction: horizontal mouse movement rotates the view left/right (yaw), vertical mouse movement tilts the view up/down (pitch)
  - **Test**: Move the mouse left — view rotates left. Move mouse right — view rotates right. Move mouse up — view tilts up. Move mouse down — view tilts down.
- [ ] **REQ-002-05**: The mouse cursor is captured (hidden and locked to the window center) during gameplay
  - **Test**: Launch the application — mouse cursor is not visible, mouse input drives camera rotation without the cursor hitting screen edges
- [ ] **REQ-002-06**: Pitch is clamped to prevent the camera from flipping upside down (approximately -89 to +89 degrees)
  - **Test**: Move the mouse up continuously — the view stops tilting before going upside down. Same for looking down.
- [ ] **REQ-002-07**: W key moves the player forward (in the direction the camera is facing), S key moves backward, A key moves left (strafe), D key moves right (strafe)
  - **Test**: Press each key individually and verify the player moves in the correct direction relative to where the camera is looking
- [ ] **REQ-002-08**: Movement speed is constant (no acceleration/deceleration) and frame-rate independent (uses time-per-frame)
  - **Test**: Movement feels the same regardless of frame rate. Player does not move faster at higher FPS.
- [ ] **REQ-002-09**: Movement is constrained to the ground plane (no flying, no falling through the floor)
  - **Test**: The player's vertical position stays constant at eye height above the ground. Walking does not cause the player to rise or sink.
- [ ] **REQ-002-10**: Input bindings use jME's named mapping system (`InputManager.addMapping`) with named constants, not hardcoded key checks in the update loop
  - **Test**: Code review — input bindings are declared as named mappings, not raw key code checks

### Should Have (P2)

- [ ] **REQ-002-11**: Basic ambient lighting exists so the ground plane and any debug geometry are clearly visible
  - **Test**: The scene is lit — objects are visible and not rendered as black silhouettes
- [ ] **REQ-002-12**: Movement speed and mouse sensitivity are defined as named constants (not magic numbers), easily adjustable
  - **Test**: Code review — a constants class or configuration object contains `MOVE_SPEED` and `MOUSE_SENSITIVITY` (or equivalent named values)

### Could Have (P3)

- [ ] **REQ-002-13**: A simple skybox or sky color is rendered (not just the default black/grey background)
  - **Test**: The sky area of the viewport shows a color or gradient rather than the engine default
- [ ] **REQ-002-14**: A few placeholder objects (colored boxes or pillars) are placed on the ground plane to provide spatial reference while moving
  - **Test**: Launch the application — at least 3 distinct objects are visible on the ground plane, helping the player perceive movement and scale

### Won't Have (this iteration)

- Jumping, crouching, or sprinting — deferred to a future movement refinement epic
- Acceleration/deceleration physics — deferred per stakeholder (constant speed is fine for now)
- Collision detection with world geometry — deferred to a future epic
- Any HUD or UI elements — deferred per stakeholder
- Sound/audio — deferred
- Multiple camera modes — only first-person

## Scope Boundaries

### In Scope

- Ground plane geometry and placeholder visuals
- First-person camera with mouse look (yaw + pitch)
- Mouse cursor capture
- WASD movement (forward, backward, strafe left, strafe right)
- Constant-speed, frame-rate-independent movement
- Ground clamping (no vertical movement)
- Named input mappings
- Basic lighting

### Out of Scope

- Any shooting mechanics (EPIC-003)
- Physics engine integration
- Collision with geometry
- Jump, crouch, sprint
- HUD, crosshair, any UI
- Audio
- Map design beyond a flat plane

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-001 | blocks this epic | Requires application shell, game loop, window, input system, and jME `SimpleApplication` | pending |
| EPIC-003 | blocked by this epic | EPIC-003 requires the camera, scene graph, and input system established here | pending |

### External Dependencies

- jMonkeyEngine 3.6+ (established in EPIC-001)

## Open Questions

- None

## Notes

- SA recommends using `BaseAppState` subclasses for each concern: `WorldState` (scene setup), `PlayerInputState` (input bindings), `PlayerControlState` (camera/movement)
- SA recommends NOT using jME's built-in `FlyByCamera` — it's a debug tool, not suitable for FPS. Build a custom camera controller.
- All movement must use `tpf` (time per frame): `position += direction * speed * tpf`
- SA recommends named input mappings over raw key checks — this is captured in REQ-002-10
- Movement should be horizontal only — project the camera's forward direction onto the XZ plane for movement calculations

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (3D rendering, first-person camera, input handling), new capability (player movement)
- **SA assessment**: Use AppState-based composition. WorldState for scene, PlayerInputState for bindings, PlayerControlState for camera/movement. Do not use FlyByCamera. Use named input mappings. Movement must be tpf-based and ground-clamped. See ADR-002 for engine rationale.
- **Resulting changes**: Added REQ-002-10 (named input mappings) per SA recommendation. Added ground-clamping as explicit requirement (REQ-002-09) per SA guidance. Notes section updated with AppState pattern guidance for SM during refinement.
- **If not consulted, justification**: N/A — consultation was mandatory and completed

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

- _None yet_

---

**Created by**: PO
**Date**: 2026-02-22
**Consulted**: SA (architecture, camera approach, input system design — see ADR-002)
