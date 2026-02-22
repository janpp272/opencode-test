# EPIC-001: Project Initialization & Application Shell

## Status: `accepted`

<!-- Valid statuses: draft | refined | in-progress | review | accepted | rejected | done | cancelled -->

## Stakeholder Request

> My goal is to program a first person shooter in the style of CSGO. Let's kick this off as small as possible, a player who can walk on a flat map and shoot. Nothing else needs to be added yet.
>
> — SR-001

## Epic Summary

Set up the foundational project infrastructure: Gradle build system, jMonkeyEngine dependency, application entry point, game loop, and a window that opens and renders an empty 3D viewport. This epic produces a runnable Linux artifact that proves the engine works and provides the shell on which all subsequent epics build.

## Business Value

Without a working project skeleton, no game code can be written. This epic unblocks all future development by establishing the build system, dependency management, application lifecycle, and packaging. It also validates the technology choice (jMonkeyEngine, per ADR-002) early, before significant code is invested.

## Requirements

### Must Have (P1)

- [x] **REQ-001-01**: A Gradle project exists in `game/` with jMonkeyEngine 3.6+ as a dependency, using `build.gradle.kts` and `settings.gradle.kts`
  - **Test**: `./gradlew build` completes successfully with no errors
- [x] **REQ-001-02**: An application entry point (`Main.java`) exists that extends jMonkeyEngine's `SimpleApplication` and can be launched
  - **Test**: `./gradlew run` opens a window with a 3D viewport
- [x] **REQ-001-03**: The application opens a window, runs a game loop, and can be cleanly shut down (close window or ESC key)
  - **Test**: Launch the application, verify the window appears, verify the game loop is running (frame counter or log output), close the window and verify clean exit (no errors, no hanging process)
- [x] **REQ-001-04**: The application is runnable on Linux as a fat JAR via `java -jar`
  - **Test**: Run `./gradlew shadowJar` (or equivalent), then `java -jar build/libs/<output>.jar` on Linux — application launches successfully
- [x] **REQ-001-05**: The project follows the package structure `com.fps.*` with an initial `core` package for the application shell
  - **Test**: Source files exist under `src/main/java/com/fps/core/`
- [x] **REQ-001-06**: The application initializes jMonkeyEngine's input system (`InputManager`) so it is available for subsequent epics
  - **Test**: A log message or code comment confirms `InputManager` is initialized and accessible (inherent in `SimpleApplication`, but verify it is not disabled or overridden)

### Should Have (P2)

- [x] **REQ-001-07**: A launcher shell script (`run.sh`) exists at the project root that builds and runs the game in one command
  - **Test**: `./run.sh` from `game/` builds (if needed) and launches the application
- [x] **REQ-001-08**: The Gradle build includes separate source sets for unit tests (`src/test/java/`)
  - **Test**: `./gradlew test` runs without errors (even if no tests exist yet, the source set is configured)

### Could Have (P3)

- [x] **REQ-001-09**: A basic logging configuration is in place (jMonkeyEngine's built-in logger or SLF4J)
  - **Test**: Application startup produces readable log output with log level info

### Won't Have (this iteration)

- 3D scene content (ground plane, objects) — that is EPIC-002
- Input bindings (WASD, mouse) — that is EPIC-002
- Any gameplay mechanics — that is EPIC-002 and EPIC-003
- CI/CD pipeline — deferred to a later epic
- Component/integration test source sets — deferred until there is code to integration-test

## Scope Boundaries

### In Scope

- Gradle project setup with jME dependency
- `Main.java` extending `SimpleApplication`
- Window creation, game loop, clean shutdown
- Fat JAR packaging for Linux
- Package structure (`com.fps.*`)
- Input system initialization (no bindings)
- Test source set configuration

### Out of Scope

- Any visual content (scene, geometry, textures)
- Any input handling beyond system initialization
- Any gameplay logic
- Deployment/distribution beyond a fat JAR
- IDE configuration files

## Dependencies

### Cross-Epic Dependencies

| Dependency | Direction | Nature | Status |
|-----------|-----------|--------|--------|
| EPIC-002 | blocked by this epic | EPIC-002 requires the application shell, game loop, and input system to exist | pending |
| EPIC-003 | blocked by this epic | EPIC-003 requires the application shell and scene graph to exist | pending |

### External Dependencies

- jMonkeyEngine 3.6+ (Maven Central / jCenter)
- Gradle wrapper (bundled with project)
- Java 17+ runtime on Linux

## Open Questions

- None — SA consultation resolved all technical questions

## Notes

- SA recommends using jME's `SimpleApplication` lifecycle — do NOT build a custom game loop (see ADR-002)
- SA recommends the AppState pattern for modularity — this epic should use `SimpleApplication` directly; AppStates are introduced in EPIC-002
- The built-in `FlyByCamera` should be disabled in this epic (it will be replaced by a custom FPS camera in EPIC-002)
- Keep jME's default ESC-to-quit behavior for now

## SA Consultation Record

- **SA consulted**: Yes
- **Consultation trigger**: New domain (3D game engine, application lifecycle), new capability (entire project foundation)
- **SA assessment**: jMonkeyEngine 3.6+ recommended over LWJGL (too low-level) and LibGDX (poor 3D/FPS support). Use `SimpleApplication` lifecycle, AppState pattern for modularity. Fat JAR for Linux packaging (native binary not viable with OpenGL). See ADR-002 for full rationale.
- **Resulting changes**: Executable defined as fat JAR (not native binary) per SA recommendation. Input system initialization added as explicit requirement per SA guidance on dependency between EPIC-001 and EPIC-002.
- **If not consulted, justification**: N/A — consultation was mandatory and completed

## PO Acceptance Record

- **Accepted / Rejected**: Accepted
- **If rejected**: _N/A_
- **Rejection cycle count**: 0

## Learnings

### Requirements insights

- All 9 requirements (6 P1, 2 P2, 1 P3) were delivered in 3 tickets totaling 8 story points. Scope was well-calibrated — no requirement needed to be descoped or deferred.
- REQ-001-06 (InputManager initialized) was inherently satisfied by SimpleApplication — making it explicit as a requirement was still valuable for traceability to EPIC-002's dependency.

### Scoping insights

- The "Won't Have" boundary was respected — no scope creep into scene content, input bindings, or gameplay. FlyByCamera was correctly disabled rather than configured, deferring camera work to EPIC-002.
- The epic was right-sized for a foundation sprint. 3 tickets with clear dependency ordering (01 -> 02 -> 03) allowed sequential delivery with no blocking.

### Stakeholder communication

- This epic is infrastructure — no visible gameplay output yet. The stakeholder deliverable is "the engine works and we can build on it." The fat JAR and run.sh prove this concretely.

### Promoted to KNOWLEDGE.md

- _None yet_

---

**Created by**: PO
**Date**: 2026-02-22
**Consulted**: SA (feasibility, engine selection — see ADR-002)
