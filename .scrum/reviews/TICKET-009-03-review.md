# Code Review: TICKET-009-03

## Review Type: `epic-ticket`
## Reference: TICKET-009-03
## Epic: EPIC-009
## Title: Mid-Air Movement Lockout and Airborne Velocity Preservation
## Status: `approved`
## Reviewed by: CO
## Date: 2026-02-23

## Branch Under Review

- **Branch**: `ticket/EPIC-009-03`
- **Target**: `epic/EPIC-009`

## Learnings Verification

- [x] **Learnings section filled in**: DEV has recorded learnings in the ticket (all four subsections populated with substantive content — what worked well, what didn't, for future reference, promoted to KNOWLEDGE.md)

## Review Checklist

### Code Cleanliness
- [x] Code is consistently formatted
- [x] Naming conventions are followed (variables, functions, files, modules)
- [x] No commented-out code left behind
- [x] No debug/console output left in production code
- [x] Functions and modules have clear, single responsibilities

### Completeness
- [x] No missing files or imports
- [x] No dead code or unused dependencies
- [x] All new files are properly referenced/exported
- [x] Configuration files are updated where needed

### Test Coverage
- [x] Tests exist for new functionality
- [x] Test files follow project test conventions
- [x] No test files are missing or empty stubs

### Code Organization
- [x] File/folder structure follows project conventions
- [x] No files in wrong directories
- [x] Module boundaries are respected

### Project Health
- [x] `.gitignore` is up to date
- [x] No secrets, credentials, or sensitive data committed
- [x] No unnecessarily large files committed

## Findings

### Must Fix (blocks integration)

_None._

### Should Fix (recommended)

_None._

### Notes (informational)

- **ADR-007 Decision 1 compliance**: `isOnGround()` is used as the authoritative signal — `characterControl.isOnGround()` is queried at the start of `update()` and stored in `boolean onGround`. The grounded/airborne branching is a clean `if (onGround) { ... } else { ... }` pattern. No manual `isAirborne` boolean exists (confirmed both by code review and reflective test `noIsAirborneBooleanField()`).
- **ADR-007 Decision 3 compliance**: Direction and speed are stored separately (`airborneDirection` as `Vector3f`, `airborneSpeed` as `float`). The airborne walk direction is computed as `airborneDirection.mult(airborneSpeed * tpf)` — `tpf` applied exactly once at point of use, preventing the double-scaling bug documented in the ADR.
- **ADR-007 Decision 4 compliance**: Sprint/sneak target speed computation (`if (sprint) ... else if (sneak) ... else ...`) is entirely within the `if (onGround)` branch. Key state tracking (`sprint = isPressed`, `sneak = isPressed`) remains in `onAction()` unconditionally — input layer is physics-state-agnostic as required.
- **REQ-009-11 (no isAirborne boolean)**: Verified — no `boolean isAirborne` field exists. The `wasOnGround` field is a transition detector (updated once per frame at the end of `update()`), not an airborne state tracker.
- **REQ-009-14 (jump guard)**: Jump is guarded by `isPressed && characterControl.isOnGround()` in `onAction()` — spacebar while airborne has no effect.
- **KL-018 (tpf scaling)**: Both grounded path (`effectiveDirection.mult(currentSpeed * tpf)`) and airborne path (`airborneDirection.mult(airborneSpeed * tpf)`) apply `tpf` correctly.
- **Test coverage**: 18 tests in `AirborneMovementTest.java` covering all acceptance criteria — field existence, type, visibility, initial values, negative test for `isAirborne`, source-level verification of `isOnGround()` usage, grounded/airborne branching, airborne direction/speed usage, tpf scaling, sprint-in-grounded-path-only, jump guard, velocity capture on transition, and `wasOnGround` update. Tests follow the KL-005 structural/reflective pattern consistently used across the project.
- **Commit convention**: Single commit with `[TICKET-009-03]` prefix as required.
- The `wasOnGround` transition detector pattern is clean — one boolean, updated at end of frame, correctly captures both jump and falling-off-ledge transitions with no special cases.
- The grounded path refactoring preserves the existing acceleration/deceleration and deceleration slide behavior from TICKET-009-02 with no functional changes.

## Integration Decision

- [x] **Approved**: Ready to merge (ticket→epic for epic-ticket reviews)
- [ ] **Changes Requested**: Must-fix items need resolution before merge
- [ ] **Blocked**: Architectural or structural issues require SA consultation

## Integration Record

- **Merged to**: `epic/EPIC-009`
- **Merge date**: 2026-02-23
- **Merge commit**: `6b0bf5f`
- **Branch deleted**: Yes

## Learnings

### Recurring issues observed

- None — code quality is consistent with prior EPIC-009 tickets.

### Conventions to reinforce or establish

- The `wasOnGround` transition detector pattern (single boolean, updated at end of frame) is a clean minimal approach for detecting state transitions from a per-frame query. Worth noting as a convention if future state transitions are needed.

### Structural observations

- `PlayerControlState.update()` is now well-structured with clear grounded/airborne branching. The grounded path handles input→direction→speed→walk, while the airborne path replays captured velocity. The separation is clean and each path has a single `setWalkDirection()` call.
- The class is growing (460 lines) but remains cohesive — all movement-related state is in one place. No extraction needed at this point.

### Promoted to KNOWLEDGE.md

- _None_

---

**Reviewed by**: CO
**SA consulted**: No (implementation follows ADR-007 decisions directly, no new patterns)
