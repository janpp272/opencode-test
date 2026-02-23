# TICKET-011-01: BlockCharacterFactory — Minecraft-Style Block Character Model

## Epic: EPIC-011
## Stakeholder Request: Minecraft-style block character model with body, head, arms and legs
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-005-01

## Traceability

- **Stakeholder request**: I want a realistic player model and NPC enemies. Stick with a minecraft-style block based player with a body, head, arms and legs all block style. (from EPIC-011 > Stakeholder Request)
- **Epic**: [EPIC-011](../../epics/EPIC-011.md)
- **Requirements addressed**: REQ-011-01, REQ-011-02, REQ-011-03, REQ-011-04, REQ-011-05, REQ-011-10, REQ-011-11
- **Branch**: `ticket/EPIC-011-01` from `epic/EPIC-011`

## Description

Create a `BlockCharacterFactory` class in package `com.fps.character` that produces a complete Minecraft-style block character as a `Node` hierarchy. The factory follows the static factory pattern established by `WeaponModelFactory` in `com.fps.weapon`.

The character model consists of:
1. **Head** — a box geometry at the top of the model
2. **Body** — a box geometry forming the torso
3. **Left/Right Arm Pivots** — pivot Nodes positioned at shoulder joints, each with a child arm Geometry offset downward from the pivot
4. **Left/Right Leg Pivots** — pivot Nodes positioned at hip joints, each with a child leg Geometry offset downward from the pivot

The pivot Node pattern is **architecturally critical** (per SA): each limb's pivot Node is positioned at the joint (shoulder/hip), and the limb Geometry is a child offset from the pivot center. This ensures that when `WalkAnimationControl` (TICKET-011-02) rotates the pivot around the X axis, the limb swings like a pendulum from the joint — not around its own center.

The overall model is approximately 1.8 units tall, matching the player's `BetterCharacterControl` capsule height (`PlayerControlState.CAPSULE_HEIGHT`).

All body parts use `Lighting.j3md` with `UseMaterialColors`, `Diffuse`, and `Ambient` parameters (KL-020). Each body part has a distinct color for visual clarity.

The factory provides named `String` constants for all child Node/Geometry names so `WalkAnimationControl` can look them up reliably.

An optional color scheme parameter (P2) allows different instances to have different colors (e.g., enemies vs. future player model).

### Files to create:
- Create: `src/main/java/com/fps/character/BlockCharacterFactory.java`
- Create: `src/test/java/com/fps/character/BlockCharacterFactoryTest.java`

## Acceptance Criteria

- [ ] **AC-01**: `BlockCharacterFactory` exists in package `com.fps.character` (REQ-011-01)
- [ ] **AC-02**: The factory has a `public static Node createBlockCharacter(AssetManager)` method that returns a `Node` (REQ-011-05)
- [ ] **AC-03**: The returned Node hierarchy contains `LeftArmPivot`, `RightArmPivot`, `LeftLegPivot`, `RightLegPivot` Nodes; each pivot has a child Geometry representing the limb (REQ-011-02)
- [ ] **AC-04**: The assembled character Node is approximately 1.8 units tall (REQ-011-03)
- [ ] **AC-05**: All Geometry children use `Lighting.j3md` material with `UseMaterialColors=true`, `Diffuse`, and `Ambient` colors set; each body part has a distinct color (REQ-011-04)
- [ ] **AC-06**: Named `String` constants exist for all child node names (e.g., `LEFT_ARM_PIVOT`, `RIGHT_ARM_PIVOT`, `LEFT_LEG_PIVOT`, `RIGHT_LEG_PIVOT`, `HEAD`, `BODY`) (REQ-011-10)
- [ ] **AC-07**: The factory has a private constructor — it is a utility class with static methods only (REQ-011-05)
- [ ] **AC-08**: The factory can produce characters with different color schemes (optional parameter or overloaded method); default colors are applied if no scheme is specified (REQ-011-11, P2)
- [ ] **AC-09**: Structural tests verify: class exists in `com.fps.character`, `createBlockCharacter` method exists with correct signature, named constants exist, returned Node has expected child hierarchy, materials use `Lighting.j3md` (per KL-005)
- [ ] **AC-10**: DEV has run the application to verify visual correctness (per KL-015) — this may require a temporary test harness or verification via TICKET-011-02/TICKET-012-02

## Technical Notes

- Follow the `WeaponModelFactory` pattern: private constructor, `public static Node` method accepting `AssetManager`.
- Per SA (ADR-008): The factory lives in `com.fps.character` (not `com.fps.enemy`) because the model is shared — enemies use it now, the player will use it later.
- Per SA: Use `Lighting.j3md` + `UseMaterialColors` + `Diffuse` + `Ambient` (KL-020). Consider a private `createLightingMaterial()` helper method, as in `WeaponModelFactory`.
- Pivot pattern: For the left arm, create a `Node("LeftArmPivot")` positioned at the left shoulder. Attach a `Geometry` child for the arm, offset downward from the pivot center by half the arm height. When this pivot is rotated around X, the arm swings like a pendulum from the shoulder.
- Character proportions (approximate): head ~0.4×0.4×0.4, body ~0.4×0.6×0.2, arms ~0.15×0.5×0.15, legs ~0.15×0.5×0.15. Total height ~1.8 units (legs 0.5 + body 0.6 + head 0.4 + spacing).
- Named constants: Use `public static final String` for node names. `WalkAnimationControl` (TICKET-011-02) will reference these constants directly — do NOT duplicate strings.

## Dependencies

- None — this is the foundational ticket for EPIC-011.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: New package (`com.fps.character`), new factory class, new pattern (pivot Node hierarchy for joint-based animation), first use of shared model factory
- **SA guidance**: Architecturally sound. Pivot Node pattern is critical — pivot at joint, limb geometry offset as child. Use factory's named constants in WalkAnimationControl (don't duplicate strings). Follow WeaponModelFactory's static factory pattern. `com.fps.character` for shared cross-domain reuse. ADR-008 documents these patterns.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-011-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-011`
- **Ticket branch**: `ticket/EPIC-011-01`
- **Commit prefix**: `[TICKET-011-01]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The WeaponModelFactory pattern was an excellent reference — following it directly kept the implementation consistent and fast. Private constructor, static factory, `createLightingMaterial()` helper all translated cleanly.
- Structural/reflective tests (KL-005) provided thorough coverage of the factory's API surface, constants, and source-level patterns without needing a jME display context.
- Source-level tests (reading the .java file as a string) effectively verified the pivot Node pattern — checking that limbs are children of pivots, not of the root character node.

### What didn't work / surprised me

- The vertical layout math required care: head (0.4) + body (0.6) + legs (0.5) = 1.5, not 1.8. The ticket anticipated this ("+ spacing") but the exact gap distribution between hip and neck needed to be worked out. Used 0.1 hip gap + 0.2 neck gap = 0.3 spacing to reach 1.8 total.
- jME Box uses half-extents, not full dimensions — this is easy to forget when the ticket describes body parts in full sizes (e.g., "0.4 x 0.4 x 0.4" head means `new Box(0.2f, 0.2f, 0.2f)`).

### For future reference

- The pivot Node pattern: pivot at joint position, geometry child offset by `-limbHeight/2` in Y. When WalkAnimationControl rotates the pivot around X, the geometry swings like a pendulum from the joint. This is the key insight for TICKET-011-02.
- The overloaded `createBlockCharacter(AssetManager, headColor, bodyColor, armColor, legColor)` method supports enemy vs. player color differentiation — TICKET-012-02 (EnemyState) can use custom colors.
- Named constants (LEFT_ARM_PIVOT, etc.) are the coupling contract with WalkAnimationControl — TICKET-011-02 should reference these constants, not duplicate the strings.

### Promoted to KNOWLEDGE.md

- _None (patterns already covered by KL-005, KL-020, and ADR-008)_

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (pivot Node pattern, shared factory architecture, ADR-008)
