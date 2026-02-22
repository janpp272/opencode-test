# TICKET-001-01: Gradle Project Setup with jMonkeyEngine Dependency

## Epic: EPIC-001
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `backlog`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-001

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-001](../../epics/EPIC-001.md)
- **Requirements addressed**: REQ-001-01, REQ-001-08
- **Branch**: `ticket/EPIC-001-01` from `epic/EPIC-001`

## Description

Set up the Gradle build system for the `game/` submodule. Create `build.gradle.kts` and `settings.gradle.kts` with jMonkeyEngine 3.6+ as a dependency, configure the Gradle wrapper, and set up the test source set (`src/test/java/`). This ticket establishes the build infrastructure that all subsequent tickets depend on — no source code can be compiled without it.

## Acceptance Criteria

- [ ] **AC-01**: `game/build.gradle.kts` exists and declares jMonkeyEngine 3.6+ dependencies (at minimum: jme3-core, jme3-desktop, jme3-lwjgl3)
- [ ] **AC-02**: `game/settings.gradle.kts` exists with the project name configured
- [ ] **AC-03**: Gradle wrapper files exist (`gradlew`, `gradlew.bat`, `gradle/wrapper/`) and are executable
- [ ] **AC-04**: `./gradlew build` completes successfully with no errors (from the `game/` directory)
- [ ] **AC-05**: A test source set is configured at `src/test/java/` — `./gradlew test` runs without errors (even with no tests)
- [ ] **AC-06**: The `java` and `application` Gradle plugins are applied with Java 17+ compatibility configured

## Technical Notes

- jME artifacts are available on Maven Central. Use `org.jmonkeyengine` group ID.
- Minimum dependencies for a desktop application: `jme3-core`, `jme3-desktop`, `jme3-lwjgl3`
- Do not configure the fat JAR plugin yet — that is TICKET-001-03
- The `application` plugin's `mainClass` should point to `com.fps.core.Main` (will be created in TICKET-001-02)

## Dependencies

- None — this is the first ticket in the project

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Foundation of entire build system, new project setup
- **SA guidance**: Use jME 3.6+ from Maven Central. Package structure: `com.fps.core` for application shell. Minimum deps: jme3-core, jme3-desktop, jme3-lwjgl3. See ADR-002 for engine rationale.
- **SA consulted during implementation**: _To be filled by DEV_

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-001-01]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-001`
- **Ticket branch**: `ticket/EPIC-001-01`
- **Commit prefix**: `[TICKET-001-01]`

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
**Consulted**: SA (build system setup, jME dependency requirements — ADR-002)
