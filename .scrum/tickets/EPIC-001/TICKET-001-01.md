# TICKET-001-01: Gradle Project Setup with jMonkeyEngine Dependency

## Epic: EPIC-001
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `done`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-001-01

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-001](../../epics/EPIC-001.md)
- **Requirements addressed**: REQ-001-01, REQ-001-08
- **Branch**: `ticket/EPIC-001-01` from `epic/EPIC-001`

## Description

Set up the Gradle build system for the `game/` submodule. Create `build.gradle.kts` and `settings.gradle.kts` with jMonkeyEngine 3.6+ as a dependency, configure the Gradle wrapper, and set up the test source set (`src/test/java/`). This ticket establishes the build infrastructure that all subsequent tickets depend on — no source code can be compiled without it.

## Acceptance Criteria

- [x] **AC-01**: `game/build.gradle.kts` exists and declares jMonkeyEngine 3.6+ dependencies (at minimum: jme3-core, jme3-desktop, jme3-lwjgl3)
- [x] **AC-02**: `game/settings.gradle.kts` exists with the project name configured
- [x] **AC-03**: Gradle wrapper files exist (`gradlew`, `gradlew.bat`, `gradle/wrapper/`) and are executable
- [x] **AC-04**: `./gradlew build` completes successfully with no errors (from the `game/` directory)
- [x] **AC-05**: A test source set is configured at `src/test/java/` — `./gradlew test` runs without errors (even with no tests)
- [x] **AC-06**: The `java` and `application` Gradle plugins are applied with Java 17+ compatibility configured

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
- **SA consulted during implementation**: No — straightforward setup following SA guidance from refinement. No new libraries or patterns introduced beyond what was prescribed.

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

- jME 3.6.1-stable artifacts resolved cleanly from Maven Central with no additional repository configuration needed
- Gradle Kotlin DSL (`build.gradle.kts`) provides good type-safety and IDE support for build configuration
- Using `.gitkeep` files to preserve the `src/main/java/com/fps/core/` and `src/test/java/` directory structure in git

### What didn't work / surprised me

- The `java.toolchain` approach (`languageVersion.set(JavaLanguageVersion.of(17))`) fails when only Java 21 is installed and Gradle toolchain auto-provisioning is not configured. Gradle does not automatically use a higher-version JDK to satisfy a lower toolchain requirement. Switched to `sourceCompatibility`/`targetCompatibility` which works correctly with any JDK >= 17.
- Gradle is not installed globally in this environment, so the wrapper had to be bootstrapped by downloading a Gradle distribution manually first.

### For future reference

- **jME version**: Using `3.6.1-stable` — the version variable is defined at the top of `build.gradle.kts` for easy updates
- **Java compatibility**: Using `sourceCompatibility`/`targetCompatibility` set to Java 17, not `java.toolchain`, to avoid toolchain auto-provisioning issues in CI or dev environments that only have a newer JDK
- **Gradle version**: Wrapper is set to Gradle 8.5
- **Test framework**: JUnit Jupiter 5.10.2 is configured with `useJUnitPlatform()` — ready for tests in subsequent tickets
- **Do NOT add fat JAR config** — that is TICKET-001-03's scope

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (build system setup, jME dependency requirements — ADR-002)
