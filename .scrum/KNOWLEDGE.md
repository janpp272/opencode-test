# Team Knowledge Base

This is the shared, cumulative knowledge base for the team. Entries are promoted here
from ticket-level learnings when they apply broadly. All roles are expected to read
relevant sections before starting new work and to contribute learnings as they emerge.

See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md) for the full knowledge sharing process.

---

## Requirements & Scoping (PO)

_Learnings about writing requirements, scoping epics, stakeholder communication._

---

## Estimation & Planning (SM)

_Learnings about estimation accuracy, sprint planning, capacity, and process._

### KL-003: Merging tightly-coupled tickets improves testability

**Source**: SPRINT-002 refinement (SA recommendation)
**Date**: 2026-02-22

Originally TICKET-002-02 (PlayerInputState) and TICKET-002-03 (PlayerControlState) were separate tickets. SA recommended merging them because input declarations without listeners produce no observable behavior — they're not independently testable. The architectural boundary is at the package level (`com.fps.player`), not between the two classes. Merging them into a single 5-point ticket was the right call.

**Rule**: When two tickets are not independently testable/demonstrable, merge them into one.

---

## Implementation & Code (DEV)

_Learnings about implementation approaches, gotchas, patterns that work._

### KL-004: Gradle shadow plugin — use `com.gradleup.shadow`

**Source**: TICKET-001-03 (SPRINT-001)
**Date**: 2026-02-22

The old `com.github.johnrengelman.shadow` plugin is unmaintained. Use `com.gradleup.shadow` v8.3.5+ for fat JAR packaging. Also, `java.toolchain` approach fails without auto-provisioning — use `sourceCompatibility`/`targetCompatibility` for Java 17 instead.

### KL-005: jME structural/reflective tests for headless CI

**Source**: TICKET-001-02, TICKET-002-01, TICKET-002-02, TICKET-003-01 (all sprints)
**Date**: 2026-02-22

jME requires a display context for runtime tests. All tests should be structural/reflective — verifying class hierarchy, method existence, constants, field types, package membership. This allows full test coverage in headless CI environments.

**Pattern**: Use JUnit 5 with `java.lang.reflect` to verify extends/implements, declared methods, field modifiers, constant values.

### KL-006: jME ParticleEmitter on-demand burst pattern

**Source**: TICKET-003-01 (SPRINT-003)
**Date**: 2026-03-10

For on-demand visual effects (muzzle flash, impact sparks), use: `emitter.setParticlesPerSec(0)` to disable auto-emission, then call `emitter.emitAllParticles()` to trigger manually. The emitter is created once and reused — no GC pressure from per-event instantiation.

### KL-007: Camera-following Node pattern

**Source**: TICKET-003-01 (SPRINT-003)
**Date**: 2026-03-10

To position 3D elements relative to the camera (muzzle flash, future weapon model, crosshair geometry), create a Node, attach it to the scene, and reposition it every frame in `update()` using `cam.getLocation()`, `cam.getDirection()`, `cam.getUp()`, and `cam.getLeft()` offsets.

### KL-008: jME AudioNode — Buffer vs Stream, playInstance vs play

**Source**: TICKET-003-02 (SPRINT-003)
**Date**: 2026-03-10

- `AudioData.DataType.Buffer` — loads entire sound into memory. Use for short effects (<1s).
- `AudioData.DataType.Stream` — streams from disk. Use for long audio (music, ambient).
- `playInstance()` — spawns independent playback, allows overlapping. Use for gunshots.
- `play()` — single-instance, stops previous playback. Use for music/loops.
- `setPositional(false)` — uniform volume regardless of listener position. Correct for first-person weapon sounds.

### KL-009: Generating placeholder audio with Python3

**Source**: TICKET-003-02 (SPRINT-003)
**Date**: 2026-03-10

Use Python3's built-in `wave` module to generate minimal placeholder WAV files: `wave.open(path, 'wb')` with a sine wave byte array. Results in tiny files (~1.3KB for 80ms mono 16-bit) that are valid and usable by jME's AudioNode.

---

## Code Quality & Integration (CO)

_Learnings about recurring code issues, conventions to enforce, integration patterns._

### KL-012: Verify jME asset paths against declared dependencies before integration

**Source**: CR-001 (S1 hotfix)
**Date**: 2026-02-22

Any call to `loadTexture()`, `loadModel()`, or `loadAsset()` in jME loads from the classpath. If the referenced asset lives in a jME module not listed in `build.gradle.kts` (e.g., `jme3-effects`, `jme3-testdata`), it will throw `AssetNotFoundException` at runtime — no compile-time safety. CO review must cross-reference every `loadTexture`/`loadAsset` call against project dependencies. Prefer programmatically generated materials (e.g., 1×1 pixel textures) over external files for simple effects.

### KL-013: Particle.j3md material parameters — use `setTexture("Texture", ...)`, NOT `setColor("Color", ...)`

**Source**: CR-001 re-fix (S1 hotfix)
**Date**: 2026-02-22

jME's `Particle.j3md` material definition does NOT define a `Color` parameter. Using `mat.setColor("Color", ...)` throws `IllegalArgumentException` at runtime. The correct approach: supply a `Texture` via `mat.setTexture("Texture", tex)`. For simple effects, create a 1×1 white pixel texture programmatically. Control visible colors via `emitter.setStartColor()` / `setEndColor()`, which multiply against the texture.

---

## Architecture & Design (SA)

_Learnings about architectural decisions, patterns, trade-offs observed in practice._

### KL-010: BaseAppState pattern is the right foundation for jME

**Source**: PI-001 (all 3 epics)
**Date**: 2026-03-10

The `BaseAppState` pattern with symmetric `initialize()`/`cleanup()` lifecycle proved robust across all 4 AppStates (WorldState, PlayerInputState, PlayerControlState, ShootingState). Clean separation, no cross-state coupling beyond shared constants. The registration order (world → input → control → shooting) naturally resolves dependencies.

### KL-011: FlyByCamera must be explicitly disabled

**Source**: TICKET-001-02 (SA guidance at refinement)
**Date**: 2026-02-22

jME's `SimpleApplication` enables `FlyByCamera` by default. It MUST be explicitly disabled (`flyCam.setEnabled(false)`) in `simpleInitApp()` before registering any custom camera controller, or it will conflict with mouse input and camera control.

---

## Collaboration & Process (Cross-Role)

_Learnings about how roles interact, communication patterns, workflow improvements._

### KL-001: PO must not orchestrate sprint execution directly

**Source**: Stakeholder escalation (prior project iteration)
**Date**: 2026-02-22

PO was directly telling DEV which tickets to implement and CO which branches to review,
bypassing SM entirely. This violates role boundaries: SM owns sprint execution, ticket
flow, and work coordination. PO defines WHAT (epics, requirements, acceptance) and
hands to SM. SM decides WHEN and coordinates WHO does the work. All agents must read
BOUNDARIES.md before acting and verify every action is within their role's domain.

**Rules**:
1. PO hands epics to SM — SM creates tickets and orchestrates sprint execution
2. PO never directly assigns work to DEV or CO (except S1/S2 CR/bugs per HOTFIX-WORKFLOW.md)
3. SM is the single orchestration point for all sprint work
4. When in doubt about authority: consult BOUNDARIES.md, then ask

### KL-002: Scrum artifacts on main are invisible to code branches — solved by submodule split

**Source**: Repository restructuring (prior project iteration)
**Date**: 2026-02-22

In a single-repo setup, `.scrum/` files committed to `main` were invisible on
`epic/*` and `ticket/*` branches created before those commits. This caused missing
sprint plans, missing tickets, and synchronization problems. The root cause is that
git branches are independent snapshots — a branch doesn't see commits made to another
branch after the branch point.

**Solution**: The repository was restructured into two repos using git submodules:
- `eng/` (outer repo) — scrum artifacts, agent configs, always on `main`
- `eng/game/` (inner repo/submodule) — source code, where branching happens

This ensures all agents always see the latest `.scrum/` files regardless of which
code branch they are working on in `game/`.
