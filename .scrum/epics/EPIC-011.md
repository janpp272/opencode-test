# EPIC-011: Block Character Model & Walk Animation System

## Status: `accepted`

## Stakeholder Request

> I want a realistic player model and NPC enemies. Stick with a minecraft-style block based player with a body, head, arms and legs all block style. Give the player a very basic walking animation while moving (swing arms and legs). Reuse the player model for enemies.

## Epic Summary

Create a reusable Minecraft-style block character model factory and a procedural walking animation system. The character model is built from jME `Box` geometry arranged in a Node hierarchy representing a humanoid figure (head, body, two arms, two legs). The animation system uses sinusoidal arm/leg swings driven by code (no imported animations, no skeletal system). Both components live in a shared `com.fps.character` package so they can be reused by the enemy system (EPIC-012) and future player model work (3rd person, multiplayer).

## Business Value

A visible character model transforms the game from an abstract physics sandbox into something that feels like an actual FPS. The block-character aesthetic (Minecraft-style) is instantly recognizable, visually charming, and cheap to produce — no 3D modeling tools, no asset pipeline, no external files. The walking animation adds life and makes enemy movement readable to the player. Building this as a shared, reusable factory ensures we don't duplicate work when we need the same model for the player later.

## Requirements

### Must Have (P1)

- [x] **REQ-011-01**: `BlockCharacterFactory` class in package `com.fps.character` produces a complete block character as a `Node` hierarchy
  - **Test**: `BlockCharacterFactory` exists in `com.fps.character`; calling the factory method returns a `Node` with child nodes/geometries for head, body, left arm, right arm, left leg, right leg

- [x] **REQ-011-02**: The character model uses a pivot Node pattern for animatable limbs — each arm and leg has a pivot Node positioned at the joint (shoulder/hip) with the limb Geometry offset as a child
  - **Test**: The returned Node hierarchy contains `LeftArmPivot`, `RightArmPivot`, `LeftLegPivot`, `RightLegPivot` Nodes; each pivot has a child Geometry representing the limb

- [x] **REQ-011-03**: The character model has Minecraft-style proportions totaling approximately 1.8 units in height (matching the player's BetterCharacterControl capsule height)
  - **Test**: The overall bounding extent of the assembled character Node is approximately 1.8 units tall

- [x] **REQ-011-04**: Each body part uses `Lighting.j3md` with `UseMaterialColors`, `Diffuse`, and `Ambient` parameters set (per KL-020) with distinct colors per body part for visual clarity
  - **Test**: All Geometry children use `Lighting.j3md` material; each has `UseMaterialColors=true`, `Diffuse`, and `Ambient` colors set

- [x] **REQ-011-05**: The factory method signature accepts an `AssetManager` parameter and returns a `Node`; the factory uses a static method pattern consistent with existing factories (e.g., `WeaponModelFactory`)
  - **Test**: The factory has a `public static Node createBlockCharacter(AssetManager)` method (or similar); no public constructor

- [x] **REQ-011-06**: `WalkAnimationControl` class in package `com.fps.character` extends jME's `AbstractControl` and produces a sinusoidal walking animation by rotating the four limb pivot Nodes around the X axis
  - **Test**: `WalkAnimationControl` exists in `com.fps.character`; it extends `AbstractControl`; it has a `controlUpdate(float tpf)` method

- [x] **REQ-011-07**: The walking animation swings arms and legs in opposition — left arm and right leg swing forward together, right arm and left leg swing forward together (natural walking gait)
  - **Test**: Visual verification — when the animation plays, opposite limbs swing in the same direction; structurally, left arm pivot and right leg pivot rotate with the same sign, right arm pivot and left leg pivot rotate with the opposite sign

- [x] **REQ-011-08**: The `WalkAnimationControl` has a method to enable/disable the animation (e.g., `setWalking(boolean)`) — when disabled, limbs return to a neutral (straight down) position
  - **Test**: `setWalking(boolean)` method exists; calling `setWalking(false)` resets all limb pivot rotations to identity (neutral)

- [x] **REQ-011-09**: The animation swing parameters (max swing angle, swing speed/frequency) are defined as named constants
  - **Test**: Constants for swing angle and swing speed exist as fields in `WalkAnimationControl`

- [x] **REQ-011-10**: All named child Nodes and Geometries in the character model use consistent, documented String names so the animation control can look them up reliably
  - **Test**: The factory uses String constants (e.g., `LEFT_ARM_PIVOT`, `RIGHT_LEG_PIVOT`) for node names; the animation control references the same constants or values

### Should Have (P2)

- [x] **REQ-011-11**: The factory method accepts an optional color scheme parameter (or uses sensible defaults) so different instances can have different colors (e.g., enemies vs. future player model)
  - **Test**: The factory can produce characters with different color schemes; default colors are applied if no scheme is specified

### Could Have (P3)

- [x] **REQ-011-12**: Head slightly bobs during walking animation for added realism
  - **Test**: Visual verification — the head node has a subtle vertical oscillation during walk animation

### Won't Have (this iteration)

- Skeletal animation system — overkill for block characters; code-driven rotation is sufficient
- Knee/elbow joint bending — limbs are single rigid boxes
- Torso sway or lean — body stays static during walk
- Texture mapping on character surfaces — solid colors only (per stakeholder: "game mechanics are what are important at first")
- Player's own model rendered in first-person view — only enemies use this model for now

## Scope Boundaries

### In Scope

- `BlockCharacterFactory` in `com.fps.character` — static factory producing the character Node hierarchy
- `WalkAnimationControl` in `com.fps.character` — AbstractControl for sinusoidal limb animation
- Pivot Node pattern for correct joint-based rotation
- `Lighting.j3md` materials with distinct per-body-part colors (KL-020)
- Structural/reflective tests for both classes (KL-005)
- Named constants for node names, dimensions, and animation parameters

### Out of Scope

- Enemy spawning, AI, or patrol behavior — EPIC-012
- Integration into the scene graph (attaching to rootNode) — EPIC-012
- Registration in `Main.java` — EPIC-012
- Player model visibility in first-person — deferred to future PI
- Any existing AppState modifications — this epic introduces new classes only

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-012 | blocked by this epic | EPIC-012 needs the character model and animation to create enemies | pending |

### External Dependencies

- None — uses jME built-in `Box`, `Node`, `Geometry`, `AbstractControl`, `Lighting.j3md`

## Open Questions

- None — SA consultation resolved all architectural questions.

## Notes

- SA recommends the pivot Node pattern (pivot at joint, limb geometry offset as child) to ensure correct pendulum-style animation. Without this, limbs rotate around their center, which looks wrong. This is the single most important implementation detail.
- SA recommends `com.fps.character` as the shared package (not `com.fps.enemy`) to avoid wrong dependency direction when the player model is added later.
- SA recommends `AbstractControl` over AppState-level animation because animation is a per-entity concern. Multiple enemies each get their own `WalkAnimationControl` instance — no centralized loop needed.
- The character height (~1.8 units) matches the player's `BetterCharacterControl` capsule so enemies are human-scale relative to the player's perspective.
- Follow the material creation pattern from KL-020: `Lighting.j3md` + `UseMaterialColors=true` + `Diffuse` + `Ambient`.
- ADR-008 will be created by SA to document the AbstractControl pattern and shared model factory decisions.

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (procedural 3D models, procedural animation), new package (`com.fps.character`), new pattern (`AbstractControl` for per-entity behavior)
- **SA assessment**: Fully feasible with jME built-ins. Recommends: (1) pivot Node hierarchy for joint-based rotation; (2) `AbstractControl` for animation — jME-native per-entity pattern; (3) `com.fps.character` as shared package for cross-domain reuse; (4) factory method pattern consistent with `WeaponModelFactory`; (5) sinusoidal rotation with opposite signs for natural gait; (6) ~1.8 unit total height to match player capsule. ADR-008 warranted for the new patterns.
- **Resulting changes**: Added REQ-011-02 (pivot Node pattern) based on SA's risk assessment about incorrect rotation centers. Added REQ-011-10 (named constants for node lookups) based on SA's recommendation for reliable animation-model coupling. Added REQ-011-11 (color scheme parameter) as P2 based on SA's reuse architecture.

## PO Acceptance Record

- **Accepted / Rejected**: Accepted
- **Date**: 2026-02-23
- **If rejected**: _N/A_
- **Rejection cycle count**: 0
- **Validation summary**: All 10 P1 requirements satisfied. P2 (REQ-011-11, optional color scheme) satisfied via overloaded factory method. P3 (REQ-011-12, head bob) satisfied with subtle sinusoidal bob at 2x limb frequency. Both tickets (TICKET-011-01, TICKET-011-02) reviewed and approved by CO. TICKET-011-02 had one fix cycle (ClassCastException on head cast — resolved). Code is clean, well-documented, follows all project conventions (KL-005, KL-020, ADR-008). Epic is ready for CO integration to `game/main`.

## Learnings

### Requirements insights

- All 12 requirements (10 P1, 1 P2, 1 P3) were satisfied — the ticket decomposition mapped cleanly to requirements with no gaps or orphaned requirements.
- The pivot Node pattern (REQ-011-02) proved critical as SA predicted — it was the architectural key that made the animation (REQ-011-07) work correctly. Good call making it a separate P1 requirement.

### Scoping insights

- The two-ticket decomposition (factory + control) was well-calibrated at 5 points each. Clean separation of concerns with a clear contract (named constants) between them.
- Including REQ-011-11 (color scheme, P2) in the factory ticket was efficient — it required minimal incremental effort (method overload + delegation) and avoids a future change to the factory API.

### Stakeholder communication

- The stakeholder's request ("minecraft-style block based player with a body, head, arms and legs" + "very basic walking animation while moving") is fully addressed. The block character model matches the description, and the sinusoidal walk animation provides the requested arm/leg swinging.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: PO
**Date**: 2026-02-23
**Consulted**: SA (character model architecture, animation pattern, package structure, pivot Node hierarchy)
