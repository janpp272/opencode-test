# TICKET-001-02: Main Application Entry Point and Shell

## Epic: EPIC-001
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `backlog`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-001

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-001](../../epics/EPIC-001.md)
- **Requirements addressed**: REQ-001-02, REQ-001-03, REQ-001-05, REQ-001-06
- **Branch**: `ticket/EPIC-001-02` from `epic/EPIC-001`

## Description

Create the `Main.java` application entry point that extends jMonkeyEngine's `SimpleApplication`. This establishes the game loop, opens a window with a 3D viewport, and ensures clean shutdown. The class lives in the `com.fps.core` package. FlyByCamera must be explicitly disabled — it's a debug tool that will conflict with the custom FPS camera in EPIC-002. The InputManager should be initialized and accessible (inherent in SimpleApplication, but must not be disabled or overridden).

## Acceptance Criteria

- [ ] **AC-01**: `Main.java` exists at `src/main/java/com/fps/core/Main.java` and extends `SimpleApplication`
- [ ] **AC-02**: `./gradlew run` opens a window with a 3D viewport (empty scene is fine)
- [ ] **AC-03**: The game loop is running — verified by log output or observable frame updates
- [ ] **AC-04**: Closing the window or pressing ESC results in clean exit (no errors, no hanging process)
- [ ] **AC-05**: FlyByCamera is explicitly disabled (`flyCam.setEnabled(false)`)
- [ ] **AC-06**: `InputManager` is initialized and accessible (not disabled or overridden)
- [ ] **AC-07**: The source file is in the `com.fps.core` package

## Technical Notes

- `SimpleApplication` provides the game loop, window, and input system by default. Override `simpleInitApp()` for initialization.
- FlyByCamera is enabled by default in `SimpleApplication`. It must be disabled to prevent conflict with the custom FPS camera in EPIC-002. Call `flyCam.setEnabled(false)` in `simpleInitApp()`.
- Keep jME's default ESC-to-quit behavior (do not disable `INPUT_MAPPING_EXIT`).
- AppStates will be added in EPIC-002 and EPIC-003. For now, `simpleInitApp()` just disables FlyByCamera and performs any minimal setup.
- SA note: AppState registration order matters in jME — states initialize in registration order. This will be relevant in EPIC-002.

## Dependencies

- TICKET-001-01 (Gradle project must be set up first)

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Application lifecycle foundation, entry point for entire game
- **SA guidance**: Use SimpleApplication lifecycle. Disable FlyByCamera explicitly. AppStates will be introduced in EPIC-002. Keep default ESC-to-quit. InputManager initialization is inherent in SimpleApplication — just verify it's not disabled. See ADR-002.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-001-02]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-001`
- **Ticket branch**: `ticket/EPIC-001-02`
- **Commit prefix**: `[TICKET-001-02]`

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- _To be filled by DEV_

### What didn't work / surprised me

- _To be filled by DEV_

### For future reference

- _To be filled by DEV_

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (SimpleApplication lifecycle, FlyByCamera disable — ADR-002)
