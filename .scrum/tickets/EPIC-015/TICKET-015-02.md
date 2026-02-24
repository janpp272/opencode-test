# TICKET-015-02: MenuButton Utility Class

## Epic: EPIC-015
## Stakeholder Request: Reusable click-based menu buttons for all menu screens
## Status: `review`
## Story Points: 2
## Assigned To: DEV
## Sprint: SPRINT-008-01

## Traceability

- **Stakeholder request**: Add a start menu, pause menu, settings, death screen buttons, and full game reset
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-29, REQ-015-30
- **Branch**: `ticket/EPIC-015-02` from `epic/EPIC-015`

## Description

Create a reusable `MenuButton` utility class in `com.fps.menu` that encapsulates a clickable button using jME's guiNode primitives (Quad background + BitmapText label + 2D bounding-box hit testing). All menu screens (MainMenuState, PauseMenuState, SettingsMenuState) and death screen buttons will use this class for consistent look and behavior.

The button should:
- Render a Quad background with a BitmapText label centered on it
- Provide an `isClicked(float cursorX, float cursorY)` method for 2D hit testing
- Provide hover detection and a basic visual hover effect (color change)
- Attach to / detach from a parent Node
- Follow KL-022 z-ordering conventions (background at z=1, text at z=2)

## Acceptance Criteria

- [ ] **AC-01**: `MenuButton` class exists in `com.fps.menu` package
- [ ] **AC-02**: Constructor accepts label text, position, size, and creates a Quad background + BitmapText label
- [ ] **AC-03**: `isClicked(float cursorX, float cursorY)` returns true when coordinates fall within the button's bounding box
- [ ] **AC-04**: Button has a hover detection method (e.g., `isHovered(float cursorX, float cursorY)`)
- [ ] **AC-05**: Button provides visual hover effect — background color changes when hovered
- [ ] **AC-06**: `attachTo(Node parent)` and `detachFromParent()` methods handle scene graph attachment
- [ ] **AC-07**: Uses `Unshaded.j3md` for the Quad background (KL-022)
- [ ] **AC-08**: Z-ordering follows KL-022 conventions (background z=1, text z=2)
- [ ] **AC-09**: Structural tests verify class existence, method signatures, package membership
- [ ] **AC-10**: `./gradlew check` passes

## Technical Notes

- Package: `com.fps.menu` (new package)
- Use `Quad` + `Unshaded.j3md` for background, same pattern as HudState hotbar slots (KL-022)
- BitmapText centered within the Quad bounds
- Hit testing: simple 2D AABB — `cursorX >= x && cursorX <= x+width && cursorY >= y && cursorY <= y+height`
- Note: jME guiNode Y=0 is bottom of screen, Quad origin is bottom-left corner
- Hover color: lighter shade or highlighted variant of default color
- This class is a utility — it doesn't extend AppState

## Dependencies

- None — standalone utility class

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: New UI pattern — reusable button component
- **SA guidance**: Programmatic guiNode UI, Quad + BitmapText + 2D hit-testing, consistent with HudState pattern (KL-022). No external UI library.
- **SA consulted during implementation**: No — implementation followed established patterns (Quad+Unshaded+BitmapText from HudState/KL-022). No new libraries, patterns, or structural changes introduced.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-015-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-02`
- **Commit prefix**: `[TICKET-015-02]`

## Re-estimation

- **Original estimate**: 2 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- HudState provided an excellent reference implementation for the Quad + Unshaded.j3md + BitmapText pattern. The MenuButton constructor closely follows the same structure (material creation, quad geometry, BitmapText positioning).
- Wrapping background and label in a container Node simplifies attachTo/detachFromParent — one call handles both geometries.
- The structural/reflective test pattern (KL-005) was straightforward to apply; all 26 tests pass in headless CI with no jME runtime context needed.

### What didn't work / surprised me

- KL-026 hit immediately: the Javadoc mentioned "ActionListener" by name to describe what MenuButton does NOT do, and the source-level absence test caught it. Had to rephrase documentation to avoid naming the forbidden class. This is the third time KL-026 has applied — the pattern is reliable.

### For future reference

- BitmapText renders from its top-left corner, so vertical centering requires `y + (height + lineHeight) / 2` — not `y + (height - lineHeight) / 2`. This is because guiNode Y=0 is at the bottom and BitmapText's setLocalTranslation y specifies the top of the text.
- The `updateHover` method tracks previous hover state to avoid redundant material color changes every frame. This is a minor optimization but keeps the pattern clean for menu AppStates that call updateHover in their update loop.

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation)
