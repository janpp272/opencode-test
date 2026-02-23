# TICKET-013-04: HUD Integration — Health Display & Death Screen

## Epic: EPIC-013
## Stakeholder Request: Wire the existing HUD health display to real health. At 0 HP: display "You Died".
## Status: `review`
## Story Points: 3
## Assigned To: DEV
## Sprint: SPRINT-006-02

## Traceability

- **Stakeholder request**: "Wire the existing HUD health display to real health. At 0 HP: freeze game and display 'You Died'."
- **Epic**: [EPIC-013](../../epics/EPIC-013.md)
- **Requirements addressed**: REQ-013-16, REQ-013-17
- **Branch**: `ticket/EPIC-013-04` from `epic/EPIC-013`

## Description

Wire `HudState` to read and display the player's real health value from `PlayerHealthState`, and display a "You Died" message when the player dies.

**Health display** (REQ-013-16): `HudState` currently does not display health (the HUD shows ammo, hotbar, crosshair, and reload indicator). Add a health display element that reads `PlayerHealthState.getHealth()` each frame and displays the current health value. The health display should replace any placeholder/hardcoded health value. Position the health display in a visible, non-overlapping location (e.g., lower-left area, complementing the ammo counter in the lower-right).

**Death screen** (REQ-013-17): When `PlayerHealthState.isAlive()` returns `false`, `HudState` displays a prominent "You Died" message on screen. This should be:
- Large text, centered on screen
- Visible and prominent (e.g., red text)
- Displayed as an overlay on top of existing HUD elements

`HudState` is a read-only consumer (per ADR-006, ADR-009) — it reads from `PlayerHealthState` via `getState()`, just as it already reads from `WeaponState` and `InventoryState`.

**HUD element lifecycle**: New HUD elements (health text, death message) must be created in `initialize()`, cleaned up in `cleanup()`, and updated in `update(float tpf)`. The death message should be hidden initially (`CullHint.Always`) and shown when `!isAlive()`.

## Acceptance Criteria

- [ ] **AC-01**: `HudState` source references `PlayerHealthState` — reads health via `getState(PlayerHealthState.class).getHealth()`.
- [ ] **AC-02**: Health display shows the current integer health value. No hardcoded health value (e.g., "100") in the HUD display logic after wiring.
- [ ] **AC-03**: Health display updates each frame to reflect damage taken — value decreases as the enemy damages the player.
- [ ] **AC-04**: A "You Died" message is displayed prominently on screen when `PlayerHealthState.isAlive()` returns `false`.
- [ ] **AC-05**: The death message is hidden when the player is alive and shown when the player is dead.
- [ ] **AC-06**: New HUD elements (health text, death message) are properly cleaned up in `HudState.cleanup()` — removed from guiNode.
- [ ] **AC-07**: Health display and death message do not overlap with existing HUD elements (crosshair, ammo counter, hotbar, reload indicator).
- [ ] **AC-08**: All tests pass with `./gradlew check`. No regressions in existing tests.
- [ ] **AC-09**: Application launches with `./run.sh`. Health displays on HUD. When player is damaged to 0 HP, "You Died" appears. Health value updates in real-time.

## Technical Notes

- KL-022: HUD geometry z-ordering — use appropriate z-values for layered elements. Death message should be at a higher z than other HUD elements.
- Use `BitmapText` for health display and death message — consistent with existing HUD elements.
- Use `Unshaded.j3md` for any background geometry (per KL-022 — HUD elements don't respond to 3D lighting).
- `HudState` already uses `getState()` to read from `WeaponState` and `InventoryState` — follow the same pattern for `PlayerHealthState`.
- The death message can use `Spatial.CullHint.Always` to hide and `CullHint.Inherit` to show — same pattern as the reload indicator.
- Health display positioning: lower-left area is currently unused. Consider a "HP: 100" format.

## Dependencies

- **TICKET-013-03**: Requires `PlayerHealthState` to be implemented with `getHealth()`, `getMaxHealth()`, and `isAlive()` methods.

## SA Consultation Record

- **SA consulted at refinement**: Yes
- **Consultation trigger**: Modifying HudState to consume new AppState
- **SA guidance**: ADR-009 — HudState is a read-only consumer of PlayerHealthState, following the same pattern as WeaponState and InventoryState consumption. ADR-006 established this pattern.
- **SA consulted during implementation**: No — implementation followed ADR-009 and ADR-006 guidance exactly. No new libraries, patterns, or structural changes introduced. The health display and death screen follow the same read-only consumer pattern already established for WeaponState and InventoryState.

## Definition of Done

This is the **single source of truth** for ticket completion. A ticket is done when:

- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] No regressions in existing tests
- [ ] Code follows project conventions
- [ ] All code commits use `[TICKET-013-04]` prefix
- [ ] Feature branch ready for CO review (status set to `review`)
- [ ] CO review approved and feature branch merged to epic branch by CO
- [ ] Learnings section filled in (see guidance below)
- [ ] Ticket status updated to `done`

## Branch & Commits

- **Repository**: All code branches are in the `game/` submodule (see [BRANCHING.md](../../BRANCHING.md))
- **Epic branch**: `epic/EPIC-013`
- **Ticket branch**: `ticket/EPIC-013-04`
- **Commit prefix**: `[TICKET-013-04]` (see [BRANCHING.md](../../BRANCHING.md) for conventions)

## Re-estimation

- **Original estimate**: 3 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- The existing HudState patterns (CullHint for visibility toggling, BitmapText for text elements, getState() for read-only consumption) made this a clean, formulaic addition. Following the reload indicator's CullHint.Always/Inherit pattern for the death message was straightforward.
- KL-022's z-ordering convention (backgrounds z=1, text z=2) extended naturally — health text at z=2, death message at z=3 for above-all layering.
- Using PlayerHealthState.MAX_HEALTH as the initial health text value avoids hardcoding and stays consistent if the constant ever changes.

### What didn't work / surprised me

- Nothing surprising — this was a 3-point ticket that matched expectations. The pattern was well-established by prior HUD work (ammo, hotbar, reload indicator).

### What I'd do differently next time

- Nothing — the ticket scope was well-defined and the existing patterns made implementation straightforward.

### For future reference

- Death message centering uses line width/height after setText() — if the font or text changes, the centering calculation in initialize() may need updating. For dynamic text changes, re-centering would need to happen in update().
- The death message CullHint is set to Inherit when dead but never set back to Always — this is correct because there is no respawn mechanic currently. If respawn is added, the death message visibility would need to be toggled back.

### Promoted to KNOWLEDGE.md

- _None — no broadly applicable new learnings. All patterns used were already documented in KL-022 and KL-005._

---

**Created by**: SM
**Date**: 2026-02-23
**Estimated by**: SM
**Consulted**: SA (ADR-009 — HUD as read-only consumer of PlayerHealthState)
