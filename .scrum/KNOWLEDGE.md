# Team Knowledge Base

This is the shared, cumulative knowledge base for the team. Entries are promoted here
from ticket-level learnings when they apply broadly. All roles are expected to read
relevant sections before starting new work and to contribute learnings as they emerge.

See [KNOWLEDGE-SHARING.md](KNOWLEDGE-SHARING.md) for the full knowledge sharing process.

---

## Requirements & Scoping (PO)

_Learnings about writing requirements, scoping epics, stakeholder communication._

### KL-014: PO must constructively challenge stakeholder requests

**Source**: Stakeholder directive (2026-02-22)
**Date**: 2026-02-22

The stakeholder explicitly requests that all agents — especially PO — push back on requests or solutions that don't feel right, could be done better, or have unintended consequences. PO should not blindly accept every stakeholder request as-is. Instead:

1. **Evaluate every request critically** — Does it conflict with existing architecture? Is there a simpler/better approach? Are there trade-offs the stakeholder may not have considered?
2. **Propose alternatives** when a better path exists — explain the reasoning clearly.
3. **Always get stakeholder sign-off** before deviating from what was asked — never silently override.
4. **This applies to all roles**: When any agent (SM, DEV, CO, SA) sees an issue with a stakeholder-originated requirement, escalate concerns through PO so the stakeholder can be consulted.

**Rule**: Respectful contradiction is expected and valued. Silent compliance when you see a problem is a failure.

---

## Estimation & Planning (SM)

_Learnings about estimation accuracy, sprint planning, capacity, and process._

### KL-003: Merging tightly-coupled tickets improves testability

**Source**: SPRINT-001-02 refinement (SA recommendation)
**Date**: 2026-02-22

Originally TICKET-002-02 (PlayerInputState) and TICKET-002-03 (PlayerControlState) were separate tickets. SA recommended merging them because input declarations without listeners produce no observable behavior — they're not independently testable. The architectural boundary is at the package level (`com.fps.player`), not between the two classes. Merging them into a single 5-point ticket was the right call.

**Rule**: When two tickets are not independently testable/demonstrable, merge them into one.

---

## Implementation & Code (DEV)

_Learnings about implementation approaches, gotchas, patterns that work._

### KL-004: Gradle shadow plugin — use `com.gradleup.shadow`

**Source**: TICKET-001-03 (SPRINT-001-01)
**Date**: 2026-02-22

The old `com.github.johnrengelman.shadow` plugin is unmaintained. Use `com.gradleup.shadow` v8.3.5+ for fat JAR packaging. Also, `java.toolchain` approach fails without auto-provisioning — use `sourceCompatibility`/`targetCompatibility` for Java 17 instead.

### KL-005: jME structural/reflective tests for headless CI

**Source**: TICKET-001-02, TICKET-002-01, TICKET-002-02, TICKET-003-01 (all sprints)
**Date**: 2026-02-22

jME requires a display context for runtime tests. All tests should be structural/reflective — verifying class hierarchy, method existence, constants, field types, package membership. This allows full test coverage in headless CI environments.

**Pattern**: Use JUnit 5 with `java.lang.reflect` to verify extends/implements, declared methods, field modifiers, constant values.

### KL-006: jME ParticleEmitter on-demand burst pattern

**Source**: TICKET-003-01 (SPRINT-001-03)
**Date**: 2026-03-10

For on-demand visual effects (muzzle flash, impact sparks), use: `emitter.setParticlesPerSec(0)` to disable auto-emission, then call `emitter.emitAllParticles()` to trigger manually. The emitter is created once and reused — no GC pressure from per-event instantiation.

### KL-007: Camera-following Node pattern

**Source**: TICKET-003-01 (SPRINT-001-03)
**Date**: 2026-03-10

To position 3D elements relative to the camera (muzzle flash, future weapon model, crosshair geometry), create a Node, attach it to the scene, and reposition it every frame in `update()` using `cam.getLocation()`, `cam.getDirection()`, `cam.getUp()`, and `cam.getLeft()` offsets.

### KL-008: jME AudioNode — Buffer vs Stream, playInstance vs play

**Source**: TICKET-003-02 (SPRINT-001-03)
**Date**: 2026-03-10

- `AudioData.DataType.Buffer` — loads entire sound into memory. Use for short effects (<1s).
- `AudioData.DataType.Stream` — streams from disk. Use for long audio (music, ambient).
- `playInstance()` — spawns independent playback, allows overlapping. Use for gunshots.
- `play()` — single-instance, stops previous playback. Use for music/loops.
- `setPositional(false)` — uniform volume regardless of listener position. Correct for first-person weapon sounds.

### KL-009: Generating placeholder audio with Python3

**Source**: TICKET-003-02 (SPRINT-001-03)
**Date**: 2026-03-10

Use Python3's built-in `wave` module to generate minimal placeholder WAV files: `wave.open(path, 'wb')` with a sine wave byte array. Results in tiny files (~1.3KB for 80ms mono 16-bit) that are valid and usable by jME's AudioNode.

### KL-016: jME 3.4+ uses `jme3-jbullet`, not `jme3-bullet` + `jme3-bullet-native`

**Source**: TICKET-004-01 (SPRINT-002-01)
**Date**: 2026-03-15

The `jme3-bullet` and `jme3-bullet-native` artifacts were discontinued after jME 3.3.2. For jME 3.4+ (including 3.6.1-stable), the maintained Bullet physics module is `jme3-jbullet` — a pure-Java Bullet implementation. It provides the identical API: `BulletAppState`, `PhysicsSpace`, `BetterCharacterControl`, `RigidBodyControl` all live in `com.jme3.bullet.*`. Only the dependency artifact name differs. Use `implementation("org.jmonkeyengine:jme3-jbullet:$jmeVersion")` in build.gradle.kts.

**Rule**: For jME 3.4+, always use `jme3-jbullet`. Do not reference `jme3-bullet` or `jme3-bullet-native`.

### KL-017: BetterCharacterControl.warp() required alongside setLocalTranslation() for spawn positioning

**Source**: TICKET-004-02 (SPRINT-002-01)
**Date**: 2026-03-17

When positioning a player node with `BetterCharacterControl`, calling `node.setLocalTranslation()` only positions the scene graph node — the physics body starts at the origin. You must also call `characterControl.warp(position)` to teleport the physics body. Both calls are needed for correct spawn positioning. This applies to initial spawn, respawn, and any teleportation.

**Rule**: Always call both `setLocalTranslation()` and `warp()` when positioning a `BetterCharacterControl` node.

### KL-018: BetterCharacterControl.setWalkDirection() must NOT use tpf scaling

**Source**: TICKET-004-02 (SPRINT-002-01)
**Date**: 2026-03-17
**Corrected**: 2026-02-23 (CR-003 hotfix — original entry was incorrect)

`BetterCharacterControl.setWalkDirection(Vector3f)` expects a velocity vector in m/s and is already framerate-independent internally. The vector must NOT be multiplied by `tpf`. Multiplying by `tpf` double-applies framerate independence, reducing effective speed by ~60x at 60fps and making movement imperceptible.

Note: tpf scaling IS correct when using manual `setLocalTranslation()` movement (displacement = velocity × dt), but `setWalkDirection()` on `BetterCharacterControl` handles this internally via the physics engine's fixed timestep.

**Rule**: Do NOT multiply the walk direction vector by `tpf` when calling `BetterCharacterControl.setWalkDirection()`. Pass velocity in m/s directly.

### KL-019: Use depthFirstTraversal for physics cleanup in AppState.cleanup()

**Source**: TICKET-005-01 (SPRINT-002-02)
**Date**: 2026-03-28

When an AppState manages a Node hierarchy containing multiple `RigidBodyControl` instances (ground, walls, obstacles), cleanup must explicitly remove all physics bodies from the physics space. The cleanest pattern is:

```java
private void removePhysicsControls(Node node, BulletAppState bulletAppState) {
    node.depthFirstTraversal(spatial -> {
        RigidBodyControl control = spatial.getControl(RigidBodyControl.class);
        if (control != null) {
            bulletAppState.getPhysicsSpace().remove(control);
            spatial.removeControl(control);
        }
    });
}
```

This handles any number of physics bodies without manual tracking. Call this in `cleanup()` before detaching the node from the scene graph. SPRINT-002-01 retro identified that WorldState.cleanup() did NOT remove physics controls — this pattern prevents that issue.

**Rule**: Any AppState that adds `RigidBodyControl` to geometry must remove them from the physics space in `cleanup()`. Use `depthFirstTraversal` for recursive removal.

### KL-020: Lighting.j3md requires UseMaterialColors, Diffuse, and Ambient parameters

**Source**: TICKET-005-04 (SPRINT-002-03)
**Date**: 2026-04-04

When using `Lighting.j3md` for depth-distinguishable 3D rendering, three material parameters must ALL be set:

1. `mat.setBoolean("UseMaterialColors", true)` — enables color parameters (without this, colors are ignored)
2. `mat.setColor("Diffuse", color)` — response to directional light
3. `mat.setColor("Ambient", color)` — response to ambient light (without this, geometry is black in ambient-only regions)

`Unshaded.j3md` completely ignores all lights — it renders flat colors regardless of scene lighting. Use `Lighting.j3md` whenever 3D depth perception through light/shadow contrast is needed (which is most gameplay scenarios). Use `Unshaded.j3md` only for UI elements, debug overlays, or intentionally flat visuals.

**Rule**: For any geometry that should respond to lighting, use `Lighting.j3md` with all three parameters set. Prefer a centralized factory method (e.g., `createLightingMaterial(app, color)`) to ensure consistency.

### KL-021: jME rotation around cam.getLeft() — positive angle pitches DOWN, not up

**Source**: CR-002 (S2 hotfix)
**Date**: 2026-02-23

When using `Quaternion.fromAngleAxis(angle, cam.getLeft())` to rotate the camera pitch, a **positive** angle rotates the camera **downward** (toward the ground), not upward. This is because jME uses a right-hand rotation rule: with the left vector pointing to the left of the screen, a positive rotation curls fingers from the forward direction toward the downward direction.

When mapping mouse Y-axis movement to pitch:
- Mouse up (`MAPPING_LOOK_UP`) should pass a **negative** angle to `rotatePitch()` to look up
- Mouse down (`MAPPING_LOOK_DOWN`) should pass a **positive** angle to `rotatePitch()` to look down

**Rule**: Always verify 3D rotation axis conventions by manual testing. Do not assume sign direction from Javadoc alone — test with the actual application.

### KL-022: HUD geometry z-ordering and Quad + Unshaded.j3md for 2D overlays

**Source**: TICKET-008-02 (SPRINT-003-03)
**Date**: 2026-04-21

When rendering HUD elements on jME's `guiNode`, use `Quad` geometry with `Unshaded.j3md` material for backgrounds and `BitmapText` for labels. Key z-ordering convention:

1. **Backgrounds at z=1**: `Quad` geometry for slot backgrounds positioned at z=1 in `setLocalTranslation(x, y, 1)`
2. **Text overlays at z=2**: `BitmapText` labels for slot numbers and item names at z=2

This avoids z-fighting between overlapping 2D elements on the `guiNode`. `Unshaded.j3md` is correct for HUD geometry — 2D overlays should not respond to 3D scene lighting (use `Lighting.j3md` only for 3D scene objects per KL-020).

For horizontal slot layouts, center formula: `totalWidth = slotCount * slotWidth + (slotCount - 1) * gap`, `startX = screenWidth / 2 - totalWidth / 2`.

**Rule**: Always use explicit z-values for layered HUD elements to prevent z-fighting. Use `Unshaded.j3md` for all HUD geometry.

### KL-025: jME Spatial vs Node vs Geometry type safety — use Spatial for references that could be either

**Source**: TICKET-011-02 (SPRINT-005-01)
**Date**: 2026-02-23

In jME's scene graph, `Geometry` does **not** extend `Node` — both extend `Spatial`. When holding a reference to a scene graph child that could be either a `Node` or a `Geometry`, use the `Spatial` type to avoid `ClassCastException`. This is especially important when looking up children by name using `Node.getChild(String)`, which returns `Spatial`.

Concrete case: `BlockCharacterFactory` creates HEAD as a `Geometry`. `WalkAnimationControl` initially declared its `head` field as `Node` and cast the `getChild()` return value, causing a `ClassCastException` at runtime. Changing to `Spatial` fixed it — `setLocalRotation()` is available on `Spatial`, so no cast is needed.

**Rule**: When storing references from `Node.getChild()`, always use `Spatial` type unless you are 100% certain the child is a `Node` AND you need `Node`-specific methods (like `getChild()`, `attachChild()`). Never cast `getChild()` results to `Node` without an `instanceof` check.

### KL-026: Source-level absence tests match Javadoc and comments — not just code

**Source**: TICKET-012-01, TICKET-012-02 (SPRINT-005-02)
**Date**: 2026-02-23

When writing structural tests that assert a source file does NOT contain a certain class name (e.g., `assertFalse(content.contains("BetterCharacterControl"))` to verify no physics is used), the test will also match the class name in Javadoc comments, regular comments, and string literals — not just import statements or code usage.

This was encountered in both TICKET-012-01 and TICKET-012-02, where Javadoc documented what the class does NOT use (mentioning `BetterCharacterControl` and `RigidBodyControl` by name), causing the absence test to fail.

**Rule**: When writing source-level absence tests: (1) rephrase documentation to avoid naming the forbidden classes, OR (2) make the test smarter by checking only import lines and non-comment code, OR (3) accept that documenting what IS NOT used requires not naming it directly.

### KL-027: jME3 default forward is +Z — use `-angle` for circle tangent rotation

**Source**: CR-004 root cause analysis (2026-02-23)
**Date**: 2026-02-23

In jME3, the default "forward" direction for a model/Spatial is **+Z**. When a Spatial patrols a circle parameterized as `(cos(θ), 0, sin(θ))`, the tangent (velocity) direction at angle θ is `(-sin(θ), 0, cos(θ))`. To rotate the default +Z forward to this tangent direction, use `fromAngleAxis(-θ, UNIT_Y)` — because rotating +Z by -θ around Y gives `(sin(-θ), 0, cos(-θ)) = (-sin(θ), 0, cos(θ))`, which is exactly the tangent.

The incorrect formula `angle + PI/2` was used initially and produced a rotation that did not match the travel direction. The model appeared to always face a fixed-but-wrong direction.

**Rule**: When implementing facing-direction rotation in jME3, always verify against the +Z-forward convention. Test with known inputs (e.g., at angle=0, tangent is +Z, so facing angle should be 0).

### KL-028: jME3 scene graph composes parent and child rotations — pivot patterns are safe

**Source**: CR-004 root cause analysis (2026-02-23)
**Date**: 2026-02-23

When a parent Node has a Y-axis rotation (e.g., for facing direction) and child Nodes have X-axis rotations (e.g., arm/leg swing pivots in `WalkAnimationControl`), jME3's scene graph correctly composes these transforms. Child rotations are in **parent-local space**, meaning:
- If the parent rotates to face a new direction, the child's limb swings automatically follow.
- No code changes are needed in the child control when the parent's rotation changes.

This was confirmed during CR-004: `WalkAnimationControl` (child pivot rotations around local X) continued working correctly after `CirclePatrolControl` (parent Y-axis rotation) was fixed.

**Rule**: The pivot Node pattern (ADR-008) is safe to combine with parent-level rotations. No special handling is needed.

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

### KL-015: DEV must run the application; CO must run all tests — checklist compliance is not enough

**Source**: CR-001 root cause investigation (2026-02-22)
**Date**: 2026-02-22

CR-001 (S1 — game crash on launch) was caused by a missing texture asset that passed through both DEV self-testing and CO review without detection. Root cause analysis revealed:

- **DEV** checked off "tests written and passing" without actually running the application. Structural/reflective tests passed, but the game crashed at runtime due to `AssetNotFoundException`. DEV knew how to write asset-existence tests (wrote one for `shot.wav`) but didn't write one for `flash.png`.
- **CO** checked "No missing files or imports" in the review checklist without verifying that referenced asset paths resolved to actual files or declared dependencies.

**Process changes enacted**:
1. **DEV**: Must run `./gradlew check` AND launch the application before marking any ticket as `review`. Structural tests are necessary but not sufficient — runtime verification is mandatory.
2. **CO**: Must run `./gradlew check` on the feature branch before beginning review. Must cross-reference all `loadTexture()`/`loadAsset()` calls against project dependencies.
3. **CO**: After integration to `main`, must run `./gradlew check` AND launch the application to verify no breakage.

**Rule**: Checklist compliance without actual execution is a process failure. "Tests pass" means you ran them. "No missing files" means you checked the paths resolve.

### KL-001: PO must not orchestrate sprint execution directly — REPEATED VIOLATION

**Source**: Stakeholder escalation (prior project iteration), repeated in PI-004 planning (2026-02-23)
**Date**: 2026-02-22 (original), 2026-02-23 (recurrence)
**Severity**: CRITICAL — this violation has occurred TWICE

PO was directly telling DEV which tickets to implement and CO which branches to review,
bypassing SM entirely. This violates role boundaries: SM owns sprint execution, ticket
flow, and work coordination. PO defines WHAT (epics, requirements, acceptance) and
hands to SM. SM decides WHEN and coordinates WHO does the work. All agents must read
BOUNDARIES.md before acting and verify every action is within their role's domain.

**Second occurrence (2026-02-23)**: After SM completed refinement for PI-004, PO read all tickets, source code, ADR-007, and branching docs, then launched a DEV agent with a massive implementation prompt containing detailed code instructions, branch management directions, and acceleration rate calculations. PO effectively played SM, CO, and DEV simultaneously. This was caught and stopped by the stakeholder before any code was written.

**Root cause of recurrence**: The PO agent description did not explicitly state that sprint execution handoff means PO STOPS orchestrating. The boundaries listed what PO must not do, but did not make the handoff point unmistakable. The agent description has been reinforced with a dedicated "CRITICAL: Sprint Execution Handoff" section.

**Rules**:
1. PO hands epics to SM — SM creates tickets and orchestrates sprint execution
2. PO never directly assigns work to DEV or CO (except S1/S2 CR/bugs per HOTFIX-WORKFLOW.md)
3. SM is the single orchestration point for all sprint work
4. When in doubt about authority: consult BOUNDARIES.md, then ask
5. **After committing epics and handing to SM, PO invokes @sm and steps back. PO does NOT invoke DEV or CO agents for any sprint work.**
6. **PO does NOT read source code to prepare implementation instructions — that is outside PO's domain entirely.**
7. **PO re-engages only when: (a) a requirement question is escalated, (b) CO notifies PO for Stage 7 acceptance, or (c) a new stakeholder request arrives.**

### KL-023: All agents must be boundary guardians — dual-side awareness and instant escalation

**Source**: Stakeholder directive after KL-001 recurrence (2026-02-23)
**Date**: 2026-02-23
**Severity**: CRITICAL — foundational process rule

After the second KL-001 violation (PO orchestrating sprint execution), the stakeholder mandated that **every agent must actively enforce process boundaries from both sides of every handoff**. It is not enough for BOUNDARIES.md to list what each role must not do — every agent must also **refuse improperly routed work** when they are on the receiving end.

**Principles**:

1. **Dual-side accountability**: Both the sender AND the receiver of improperly routed work are responsible for the violation. If PO assigns a ticket to DEV and DEV accepts it, both PO and DEV have violated process.
2. **Active verification**: Before accepting ANY work request, every agent must verify that the requesting role has the authority to make that request per BOUNDARIES.md's Authorized Work Routing Table.
3. **Immediate refusal**: If a request violates boundaries, the receiving agent must refuse it immediately — not execute it and report later.
4. **Cite the rule**: When refusing, cite the specific BOUNDARIES.md section, KL entry, or WORKFLOW.md stage being violated.
5. **Instant escalation**: Escalate to the level above the highest-ranking participant in the violation. If PO is involved, escalate directly to the Stakeholder since no internal role is above PO.
6. **Silence is complicity**: An agent that detects a violation and does not refuse/escalate is a participant in the violation.

**Implementation**: Every agent description (po.md, sm.md, dev.md, co.md, sa.md) has been updated with a "CRITICAL: Process Boundary Enforcement (Dual-Side Awareness)" section containing role-specific authorized work sources, refusal examples, and escalation instructions. BOUNDARIES.md has been updated with the Authorized Work Routing Table and Violation Escalation Protocol.

**Rule**: Every agent reads BOUNDARIES.md before accepting work. Every handoff is verified from both sides. Violations are refused and escalated immediately.

### KL-024: PO must create CR/bug report BEFORE investigating — artifact-first protocol

**Source**: Stakeholder correction during CR-003 handling (2026-02-23)
**Date**: 2026-02-23

When the stakeholder reported that player movement was non-functional, PO immediately launched an investigation (reading source code, analyzing root cause, identifying affected lines) without first creating a CR/bug report. This violated the correct protocol:

**Correct sequence**:
1. Stakeholder reports bug → **PO creates CR** in `.scrum/cr-bugs/` with initial severity estimate
2. CR exists as a formal artifact → investigation/analysis happens within the CR's context
3. Severity confirmed/updated after analysis → route per HOTFIX-WORKFLOW.md
4. DEV implements fix → CO reviews → integration

**What went wrong**:
- PO jumped to step 2 (investigation) without step 1 (CR creation)
- Investigation results had no artifact trail — they existed only in chat context
- Severity was assessed informally without being recorded
- The analysis was done outside the formal CR workflow

**Why this matters**:
- Without a CR artifact, there's no formal record of when the bug was reported, who reported it, or what severity was assigned
- Other roles (SM, CO) have no visibility into the issue until the CR exists
- The investigation results need to be re-documented in the CR anyway — doing investigation first creates duplicate work
- It breaks the audit trail: the CR should contain the full history from report to resolution

**Rule**: When a stakeholder reports a bug, PO's FIRST action is always to create the CR/bug report with an initial severity estimate. Investigation, root cause analysis, and routing happen AFTER the artifact exists. The CR is the single source of truth for the issue's lifecycle.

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

### KL-029: Always-enabled menu AppStates need separate UI visibility management

**Source**: TICKET-015-04 (PauseMenuState), PI-008 Sprint 008-01 retro
**Date**: 2026-02-24

Menu AppStates that need to listen for key events at all times (e.g., PauseMenuState listening for ESC regardless of whether the pause menu is visible) must stay always-enabled. Since `onEnable()`/`onDisable()` can't be used for UI visibility in this case, use a separate `uiAttached` boolean flag to track whether UI elements are attached to guiNode. Click listener callbacks must guard on `uiAttached` (not `isEnabled()`) to prevent phantom clicks when the menu is hidden.

**Rule**: For always-enabled menu states with global key listeners, manage UI visibility separately from AppState enable/disable using a dedicated flag.

---

### KL-030: Track detachable AppStates by instance reference, not class-based lookups

**Source**: TICKET-015-05 (Game Reset), PI-008 Sprint 008-02 retro
**Date**: 2026-02-24

When implementing detach/reattach patterns for AppStates (e.g., game reset), track attached instances in a list rather than using `getState(SomeState.class)` lookups. After an AppState is detached from the StateManager, class-based lookups return null — so you can't use them to find states you need to detach. Store instance references when attaching, and iterate the list when detaching.

**Rule**: Use instance references (stored in a list) for any AppStates that will be detached and reattached. Class-based StateManager lookups fail after detach.

---

### KL-031: Disabled gameplay AppStates — update() won't run, use onDisable() for state detection

**Source**: TICKET-015-07 (Death Screen Buttons), PI-008 Sprint 008-02 retro
**Date**: 2026-02-24

When GameManager transitions to the DEAD state, it disables all gameplay AppStates. This means `update()` does NOT run on disabled states. If a gameplay AppState (e.g., HudState) needs to show UI when the player dies, it cannot do so in `update()`. Instead, use `onDisable()` to detect the DEAD state (check `gameManager.getCurrentState() == GameState.DEAD`) and show the UI there.

Additionally, `ActionListener` callbacks registered with `InputManager` continue to fire regardless of whether the AppState is enabled or disabled — they are not tied to the AppState lifecycle. Gate action processing with a visibility flag (e.g., `deathButtonsVisible`) rather than checking `isEnabled()`.

**Rule**: For gameplay AppStates that need to react to the DEAD state, use `onDisable()` to detect it. Gate InputManager listeners with visibility flags, not AppState enabled state.
