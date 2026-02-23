# TICKET-003-02: Placeholder Shooting Sound Effect

## Epic: EPIC-003
## Stakeholder Request: Build an FPS in the style of CS:GO — start with a player walking on a flat map and shooting (SR-001)
## Status: `done`
## Story Points: 2
## Assigned To: DEV
## Sprint: SPRINT-001-03

## Traceability

- **Stakeholder request**: CS:GO-style FPS, minimal prototype with walk + shoot (SR-001)
- **Epic**: [EPIC-003](../../epics/EPIC-003.md)
- **Requirements addressed**: REQ-003-08
- **Branch**: `ticket/EPIC-003-02` from `epic/EPIC-003`

## Description

Add a placeholder shooting sound effect that plays when the player fires. This is a P3 (Could Have) requirement — implement only if capacity allows after all P1 and P2 requirements are complete across all epics. Uses jME's audio system (`AudioNode`) to play a short sound on each shot.

## Acceptance Criteria

- [x] **AC-01**: Left mouse button click plays a sound effect
- [x] **AC-02**: The sound is short and does not overlap excessively with rapid clicks
- [x] **AC-03**: The sound uses jME's audio system (`AudioNode`)
- [x] **AC-04**: A placeholder sound file (WAV or OGG) exists in the assets directory

## Technical Notes

- jME's audio system uses `AudioNode` for sound playback. Create an `AudioNode`, set it as positional or ambient, and call `playInstance()` on each shot.
- A simple generated WAV (beep, click, or synthesized gunshot) is sufficient as a placeholder.
- The sound integration should be within `ShootingState` — no new AppState needed.
- This is P3 priority — if sprint capacity is tight, this ticket can be deferred or cancelled.

## Dependencies

- TICKET-003-01 (ShootingState must exist to add sound to)

## SA Consultation Record

- **SA consulted at refinement**: Not required
- **Consultation trigger**: None — audio is a self-contained addition within an existing AppState
- **SA guidance**: N/A — jME's AudioNode is the standard approach, no architectural implications
- **SA consulted during implementation**: Not needed — used standard jME AudioNode pattern, no new libraries or structural changes

## Definition of Done

- [x] All acceptance criteria met
- [x] Tests written and passing
- [x] No regressions in existing tests
- [x] Code follows project conventions
- [x] All code commits use `[TICKET-003-02]` prefix
- [x] Feature branch ready for CO review (status set to `review`)
- [x] CO review approved and feature branch merged to epic branch by CO
- [x] Learnings section filled in
- [x] Ticket status updated to `done`

## Branch & Commits

- **Repository**: `game/` submodule
- **Epic branch**: `epic/EPIC-003`
- **Ticket branch**: `ticket/EPIC-003-02`
- **Commit prefix**: `[TICKET-003-02]`

## Re-estimation

- **Original estimate**: 2 points
- **Re-estimated to**: _N/A_
- **Reason**: _N/A_
- **Split into**: _N/A_

## Learnings

### What worked well

- Generating the WAV file with python3's `wave` module was trivially easy — 10 lines of code for a valid 80ms placeholder beep
- jME's `AudioNode` + `playInstance()` pattern is extremely simple to integrate into an existing AppState — just 6 lines of code in initialize() and 1 line in onAction()
- The existing cooldown mechanism (0.1s) naturally prevents excessive sound overlap with rapid clicks

### What didn't work / surprised me

- The ticket task description had a very long exploration of different approaches to creating a WAV file; in practice, python3 + `wave` module was the obvious and immediate solution

### For future reference

- For placeholder audio assets, use python3's `wave` module: `wave.open(..., 'wb')` with a sine wave byte array. The resulting WAV files are tiny (~1.3KB for 80ms mono 16-bit) and valid
- jME `AudioNode` with `DataType.Buffer` loads the entire sound into memory — ideal for short sound effects. Use `DataType.Stream` for longer audio (music)
- `playInstance()` spawns independent playback instances, allowing overlapping sounds. Use `play()` for single-instance playback
- `setPositional(false)` makes audio non-spatialized (uniform volume regardless of listener position) — correct for first-person shooting sounds from the player's own weapon

### Promoted to KNOWLEDGE.md

- _None_

---

**Created by**: SM
**Date**: 2026-02-22
**Estimated by**: SM
**Consulted**: N/A (self-contained P3 feature within existing AppState)
