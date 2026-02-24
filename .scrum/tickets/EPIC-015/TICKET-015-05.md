# TICKET-015-05: Game Reset — Detach/Reattach Gameplay AppStates

## Epic: EPIC-015
## Stakeholder Request: Quitting to main menu and starting again fully resets the game
## Status: `review`
## Story Points: 5
## Assigned To: DEV
## Sprint: SPRINT-008-02

## Traceability

- **Stakeholder request**: Quitting to main menu and starting again should fully reset the game
- **Epic**: [EPIC-015](../../epics/EPIC-015.md)
- **Requirements addressed**: REQ-015-25, REQ-015-26, REQ-015-24
- **Branch**: `ticket/EPIC-015-05` from `epic/EPIC-015`

## Description

Implement the game reset mechanism in GameManager. This is SA's identified highest-risk item.

**Game Reset** = when transitioning from PAUSED/DEAD → MAIN_MENU, all gameplay AppStates must be detached. When transitioning from MAIN_MENU → PLAYING (Start clicked), fresh instances are created and attached in the correct dependency order.

Key implementation:
1. **Detach phase** (quit to menu): detach all gameplay AppStates in reverse order. Each AppState's `cleanup()` method handles its own teardown (scene graph removal, physics cleanup, listener removal). BulletAppState is NOT detached — it persists. Physics space empties naturally as AppStates remove their own physics controls in cleanup (KL-019).

2. **Reattach phase** (start new game): create fresh instances of all gameplay AppStates and attach in the correct dependency order (same as original Main.java): MapState → PlayerInputState → PlayerControlState → InventoryState → WeaponState → EnemyState → PlayerHealthState → HudState → DebugState.

3. **PlayerHealthState death notification**: Modify `PlayerHealthState.triggerDeath()` to also call `GameManager.requestState(DEAD)` so that the GameManager knows the player died (for cursor management and future death screen buttons).

4. **Post-reset verification**: After reset and restart, player health is 100, player at spawn, NPC alive and patrolling, weapon has full ammo, HUD shows correct values.

## Acceptance Criteria

- [ ] **AC-01**: GameManager has a `resetAndStartGame()` method (or equivalent) that detaches all gameplay AppStates and reattaches fresh instances
- [ ] **AC-02**: BulletAppState is NOT detached during reset — it persists across all states
- [ ] **AC-03**: Gameplay AppStates are reattached in the correct dependency order (MapState first, DebugState last)
- [ ] **AC-04**: After reset: player health is MAX_HEALTH, player at spawn point, NPC alive and patrolling
- [ ] **AC-05**: After reset: weapon has full ammo, HUD shows correct values, no stale state
- [ ] **AC-06**: PlayerHealthState.triggerDeath() calls GameManager.requestState(DEAD) for state coordination
- [ ] **AC-07**: Physics space is clean after reset — no stale physics bodies (verified by clean gameplay after restart)
- [ ] **AC-08**: Transition PAUSED → MAIN_MENU triggers detach of gameplay AppStates
- [ ] **AC-09**: Transition MAIN_MENU → PLAYING triggers fresh attach of gameplay AppStates
- [ ] **AC-10**: Structural tests verify reset method existence and AppState ordering
- [ ] **AC-11**: `./gradlew check` passes and full reset cycle works: Start → play → pause → quit to menu → start again → clean game state

## Technical Notes

- **Highest risk item per SA**: The detach/reattach ordering must match the original registration order. `initialize()` methods look up sibling states — they must find them.
- KL-019: Each AppState's `cleanup()` must properly remove physics controls. Verify MapState, PlayerControlState, and EnemyState all clean up physics.
- KL-010: Leverage existing BaseAppState `initialize()`/`cleanup()` contracts — creating fresh instances guarantees a clean slate.
- BulletAppState persists but its physics space empties as each AppState removes its own controls during cleanup, then repopulates when fresh instances are attached.
- The detach order should be reverse of attach order for clean teardown.
- GameManager should track the list of currently-attached gameplay AppState instances so it can detach them.

## Dependencies

- TICKET-015-01 (GameManager + GameState — state machine foundation)
- TICKET-015-03 (MainMenuState — "Start" triggers fresh game, "Quit to Menu" triggers reset)

## SA Consultation Record

- **SA consulted at refinement**: Yes — via EPIC-015 SA consultation
- **Consultation trigger**: Highest-risk item — game reset via detach/reattach, physics space handling
- **SA guidance**: Detach/reattach leverages existing lifecycle contracts (KL-010). BulletAppState excluded. Physics space empties during cleanup (KL-019). Dependency order on reattach must match original Main.java. Fresh instances = guaranteed clean state.
- **SA consulted during implementation**: No — implementation followed SA's pre-existing guidance from EPIC-015 consultation exactly (detach/reattach pattern, BulletAppState persistence, reverse teardown order, fresh instances for clean state). No new architectural decisions needed.

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-015-05]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-015`
- **Ticket branch**: `ticket/EPIC-015-05`
- **Commit prefix**: `[TICKET-015-05]`

## Re-estimation

- **Original estimate**: 5 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- SA's pre-refinement guidance on detach/reattach pattern was spot-on — fresh instances guarantee clean state without needing explicit field resets
- Tracking attached instances in a list (rather than doing class-based getState lookups) made both detach and applyGameplayStates much cleaner and more reliable
- BulletAppState persistence simplifies the reset — physics space empties naturally as each AppState removes its own controls in cleanup() (KL-019)
- The reverse-order detach pattern mirrors constructor/destructor ordering, preventing dependency issues during teardown

### What didn't work / surprised me

- The original `returnToMainMenu()` was detaching BulletAppState — this would have broken physics on restart since the space would be gone when new AppStates try to add controls
- The original `applyGameplayStates()` used class-based `getState()` lookups which would fail after detach (states are gone from the StateManager)
- PlayerHealthState's `triggerDeath()` was not notifying GameManager, so the cursor wouldn't become visible on death — easy to miss since the death freeze worked visually

### For future reference

- When tracking detachable AppStates, always use instance references (not class-based lookups) — the StateManager no longer knows about them after detach
- BulletAppState should be treated as infrastructure (like the StateManager itself) — attach once, never detach
- The null-check guard on BulletAppState in startGame() is essential for idempotent restart behavior

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-24
**Estimated by**: SM
**Consulted**: SA (via EPIC-015 consultation — highest risk item)
