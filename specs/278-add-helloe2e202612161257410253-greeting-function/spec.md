# Feature Specification: Add HelloE2E202612161257410253 greeting function (e2e cross-repo spawn)

**Feature Branch**: `fabrik/issue-278`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "The `pkg/greeting` package in this repo needs a new exported function that returns a per-run-unique token string. A downstream repo (`handarbeit/fabrik-test-gamma`) will import and print it, so this change must land first. This is an e2e regression fixture for the on-demand spawn-target repo init (#803) and the per-run-unique fixture token (#1308). A final assertion checks that the exact text below is present in this repo's `pkg/greeting` package."

## Background

This issue is one half of a cross-repo e2e regression scenario. It was spawned from parent issue `handarbeit/fabrik-test-gamma#3410`. The downstream repo (`handarbeit/fabrik-test-gamma`) will import a new greeting token from this repo's `pkg/greeting` package and print it. That means this change must be merged first, so the downstream module can depend on a commit that contains it.

The scenario exercises two behaviours:
- The on-demand spawn-target repo init (#803).
- The per-run-unique fixture token (#1308).

A final assertion checks that the exact function name and token literal are present in this repo's `pkg/greeting` package. Exactness therefore matters more than anything else here.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Downstream repo can obtain the run-unique token (Priority: P1)

A consumer of the `pkg/greeting` package (the downstream `fabrik-test-gamma` repo) calls `HelloE2E202612161257410253()` and receives the run-unique token string.

**Why this priority**: It is the only deliverable of this issue, and the downstream change is blocked on it.

**Independent Test**: Run `go test ./...` in this repo. The new unit test calls the function and compares the result to the expected literal.

**Acceptance Scenarios**:

1. **Given** the `pkg/greeting` package on the default branch, **When** a caller invokes `HelloE2E202612161257410253()`, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-125741-0253`.
2. **Given** the new test in `pkg/greeting/greeting_test.go`, **When** `go test ./...` runs, **Then** the test passes along with all pre-existing tests.
3. **Given** the change is merged to the default branch, **When** a downstream module resolves a commit from that branch, **Then** that commit contains the new function.

---

### Edge Cases

- The function name and the token literal are copied verbatim. No renaming, regenerating, shortening or normalising, including of the digit groups or the hyphens.
- Existing `HelloE2E...` functions and tests must remain unchanged, so no pre-existing sentinel value is altered.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `pkg/greeting/greeting.go` MUST export a function `HelloE2E202612161257410253() string`.
- **FR-002**: `HelloE2E202612161257410253()` MUST return exactly the literal `e2e-cross-repo-spawn-20261216-125741-0253`.
- **FR-003**: `pkg/greeting/greeting_test.go` MUST contain a test that asserts `HelloE2E202612161257410253()` returns exactly `e2e-cross-repo-spawn-20261216-125741-0253`.
- **FR-004**: The function name and the token literal MUST be used verbatim, with no renaming, regeneration, shortening or normalisation.
- **FR-005**: The new function and test MUST follow the style of the existing `HelloE2E...` functions and tests in the package (doc comment, plain literal return, `const want` plus `got != want` test pattern).
- **FR-006**: No existing function in the package may be changed.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `go test ./...` passes with the new test included.
- **SC-002**: The final e2e assertion finds both the function name `HelloE2E202612161257410253` and the literal `e2e-cross-repo-spawn-20261216-125741-0253` in the `pkg/greeting` package.
- **SC-003**: The change is merged to the default branch (`main`), so a downstream module can depend on a commit that contains it.

## Assumptions

- The existing `HelloE2E...` functions and tests are the style reference, since the issue asks to follow them.
- Merging to the default branch is handled by the normal pipeline (the issue carries `fabrik:yolo`). No special release or tagging step is needed.

## Out of Scope

- Changes to any existing function in the package.
- Any other repo. The downstream repo's `main.go` change is tracked separately in the parent issue.
