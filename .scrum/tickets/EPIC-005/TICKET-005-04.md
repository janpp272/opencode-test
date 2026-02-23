# TICKET-005-04: Outdoor Lighting and Visual Differentiation

## Epic: EPIC-005
## Stakeholder Request: The player needs to walk around on a map with real obstacles — an outdoor map with buildings, kept small and simple with basic colored textures
## Status: `review`
## Story Points: 2
## Assigned To: DEV
## Sprint: SPRINT-002-03

## Traceability

- **Stakeholder request**: Outdoor map with buildings, walls, crates, ramps — small and expandable, basic colored textures (from EPIC-005 > Stakeholder Request)
- **Epic**: [EPIC-005](../../epics/EPIC-005.md)
- **Requirements addressed**: REQ-005-09, REQ-005-10
- **Branch**: `ticket/EPIC-005-04` from `epic/EPIC-005`

## Description

Refine the map's lighting setup for an outdoor scene and ensure all map elements are visually distinguishable by color. TICKET-005-01 carries over basic lighting from WorldState for functional visibility; this ticket tunes the lighting to feel like an outdoor environment and ensures materials across all map elements use distinct colors for visual differentiation.

This is a visual polish pass — it does not affect physics or gameplay logic.

## Acceptance Criteria

- [ ] **AC-01**: The map has at least one directional light simulating sunlight with appropriate direction and intensity for an outdoor scene (REQ-005-09)
- [ ] **AC-02**: The map has at least one ambient light providing base illumination so no geometry is completely dark (REQ-005-09)
- [ ] **AC-03**: Different element types are visually distinguishable by color when viewing the map in-game: ground, perimeter walls, building, crates, freestanding walls, and ramp each have distinct colors (REQ-005-10)
- [ ] **AC-04**: Geometry has depth-distinguishable lighting — 3D shapes are perceivable as 3D due to light/shadow contrast (REQ-005-09)
- [ ] **AC-05**: DEV has run the application to visually verify lighting and color differentiation (per KL-015)

## Technical Notes

- Directional light: `DirectionalLight` with a direction pointing downward at an angle (e.g., `new Vector3f(-0.5f, -1f, -0.5f).normalizeLocal()`) to simulate sunlight. Use a warm white color.
- Ambient light: `AmbientLight` with a low-intensity color to fill in shadows without washing out the directional light.
- For depth perception with `Unshaded.j3md` materials: note that Unshaded materials do NOT respond to lights — they display flat colors regardless of lighting. If depth perception is needed, consider switching to `Lighting.j3md` which responds to directional and ambient lights. Discuss with SA during implementation if needed.
- Suggested color scheme: grey ground, light grey perimeter walls, beige/tan building walls, dark grey/brown roof, brown crates, medium grey freestanding walls, dark grey ramp. All via `mat.setColor("Color", ...)` for Unshaded or `mat.setColor("Diffuse", ...)` for Lighting materials.
- REQ-005-11 (P3 — shadows) is explicitly Could-Have. Only implement if time permits and it's straightforward. Do not prioritize over P2 requirements.

## Dependencies

- TICKET-005-01 (MapState must exist with basic lighting)
- TICKET-005-02 and TICKET-005-03 should be complete so all geometry types exist for color differentiation (soft dependency — colors can be applied to whatever geometry exists)

## SA Consultation Record

- **SA consulted at refinement**: Not required
- **Consultation trigger**: Visual polish only — no architectural or structural changes
- **SA guidance**: N/A. Note: if DEV considers switching from Unshaded.j3md to Lighting.j3md for depth perception, consult SA first as this changes the material paradigm.
- **SA consulted during implementation**: Not formally consulted — the ticket explicitly anticipated the Unshaded→Lighting.j3md switch as the known pattern for AC-04, and the task instructions authorized proceeding. No new architectural concerns arose.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-005-04]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-005`
- **Ticket branch**: `ticket/EPIC-005-04`
- **Commit prefix**: `[TICKET-005-04]`

## Re-estimation

- **Original estimate**: 2 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Switching from `Unshaded.j3md` to `Lighting.j3md` was straightforward — a single `createLightingMaterial()` factory method centralized the material creation pattern, making the switch clean and DRY.
- The color constants were already defined from previous tickets; this ticket only needed to tune values for visual distinctiveness and change the material paradigm.
- Reflective tests for color uniqueness (using `Set<String>` of encoded RGB values) provide strong guarantees that no two element types share the same color.

### What didn't work / surprised me

- `Unshaded.j3md` completely ignores lights — even with `DirectionalLight` and `AmbientLight` in the scene, all geometry appears as flat-colored with zero depth perception. The ticket's technical note was accurate: switching to `Lighting.j3md` was essentially mandatory for AC-04 (depth-distinguishable lighting).
- The `Lighting.j3md` material requires three parameters (`UseMaterialColors=true`, `Diffuse`, and `Ambient`) — setting `Diffuse` alone without `Ambient` makes geometry black in ambient light regions, and without `UseMaterialColors=true` the colors are ignored entirely.

### For future reference

- When using `Lighting.j3md`: always set `UseMaterialColors=true`, `Diffuse` (for directional light response), and `Ambient` (for ambient light response). Omitting any of these three causes unexpected visual behavior.
- Color constants for visual differentiation should differ in hue, not just brightness — two shades of gray are harder to distinguish than a gray and a brown, especially under directional lighting where faces at different angles already have brightness variation.
- The `createLightingMaterial()` factory pattern is reusable for any future geometry additions — just pass the desired color.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (lighting architecture — not required for visual polish)
