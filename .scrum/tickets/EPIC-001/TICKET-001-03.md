# TICKET-001-03: Fat JAR Packaging, Launcher Script, and Logging

## Epic: EPIC-001
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `done`
## Story Points: 2
## Assigned To: DEV
## Sprint: SPRINT-001-01

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-001](../../epics/EPIC-001.md)
- **Requirements addressed**: REQ-001-04, REQ-001-07, REQ-001-09
- **Branch**: `ticket/EPIC-001-03` from `epic/EPIC-001`

## Description

Configure the Gradle build to produce a fat JAR (all dependencies bundled) that can be run on Linux via `java -jar`. Create a launcher shell script (`run.sh`) that builds and runs the game in one command. Set up basic logging configuration for readable startup output.

## Acceptance Criteria

- [ ] **AC-01**: `./gradlew shadowJar` (or equivalent fat JAR task) produces a single executable JAR in `build/libs/`
- [ ] **AC-02**: `java -jar build/libs/<output>.jar` launches the application successfully on Linux
- [ ] **AC-03**: `run.sh` exists at the `game/` project root, is executable, and builds + launches the game in one command
- [ ] **AC-04**: Application startup produces readable log output with at least info-level messages
- [ ] **AC-05**: The fat JAR includes all jME dependencies (no `ClassNotFoundException` at runtime)

## Technical Notes

- The Shadow JAR plugin (`com.github.johnrengelman.shadow`) or Gradle's built-in JAR-with-dependencies approach can be used. Shadow is the most common choice for jME projects.
- The `Main-Class` manifest attribute must point to `com.fps.core.Main`.
- `run.sh` should handle the build step (`./gradlew shadowJar`) and then launch the JAR.
- For logging, jME uses `java.util.logging` by default. A basic logging.properties or programmatic configuration is sufficient.
- No dependency from other tickets depends on this ticket — it can be done in any order after TICKET-001-02.

## Dependencies

- TICKET-001-02 (needs Main class to exist for the JAR to be runnable)

## SA Consultation Record

- **SA consulted at refinement**: Not required
- **Consultation trigger**: None — packaging is a well-understood concern, no architectural decisions
- **SA guidance**: N/A — fat JAR approach already confirmed in ADR-002 (Linux executable = fat JAR, not native binary)
- **SA consulted during implementation**: Not needed — straightforward packaging, no architectural decisions

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-001-03]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-001`
- **Ticket branch**: `ticket/EPIC-001-03`
- **Commit prefix**: `[TICKET-001-03]`

## Re-estimation

- **Original estimate**: 2 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The `com.gradleup.shadow` plugin (v8.3.5) works cleanly with Gradle 8.5 — no compatibility issues
- `mergeServiceFiles()` is essential for jME fat JARs since jME uses ServiceLoader patterns internally
- The fat JAR at ~11MB includes all LWJGL native libraries automatically (1486 LWJGL entries)
- Programmatic logging config via `LogManager.readConfiguration()` with a classpath resource is clean and portable

### What didn't work / surprised me

- The `com.github.johnrengelman.shadow` plugin is unmaintained for Gradle 8.x; `com.gradleup.shadow` is the actively maintained fork — this distinction matters
- jME's asset loader warnings (ogre, fbx, gltf loaders) are expected when those optional plugins aren't on the classpath — they are cosmetic, not errors

### For future reference

- Shadow plugin: use `com.gradleup.shadow` (not the old `johnrengelman` one) for Gradle 8+
- Always use `mergeServiceFiles()` in shadowJar config when bundling jME — service descriptors must be merged, not overwritten
- The `archiveClassifier.set("all")` produces `fps-game-0.1.0-SNAPSHOT-all.jar` alongside the regular slim JAR
- logging.properties format string: `[%4$s] %3$s - %5$s%6$s%n` gives clean single-line output with level and logger name

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: SA (fat JAR confirmed by ADR-002)
