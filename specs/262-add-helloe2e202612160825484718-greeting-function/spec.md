# Feature Specification: Add per-run-unique greeting function to the delta repo

**Feature Branch**: `fabrik/issue-262`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "Feature Specification: Add per-run-unique greeting function to the delta repo. Problem: `handarbeit/fabrik-test-gamma` needs to call a new exported greeting function from this repo's `pkg/greeting` package. That function does not exist yet. This change must land first, because the gamma repo cannot import a function that does not exist. This is an end-to-end regression scenario for on-demand spawn-target repo initialization (#803) and the per-run-unique fixture token (#1308). The function name and string literal contain a per-run-unique token that a later assertion checks, so they must be used exactly as written. Requirements: FR-001: `pkg/greeting/greeting.go` MUST export a function `HelloE2E202612160825484718() string` that returns exactly the string `e2e-cross-repo-spawn-20261216-082548-4718`. FR-002: `pkg/greeting/greeting_test.go` MUST contain a test for that function that passes and asserts the exact returned string. FR-003: The function name and string literal MUST be used verbatim. Do not rename, regenerate, 'correct' or substitute them. FR-004: Follow the style of the existing functions and tests in the same files, including naming, comments and test structure. Note that the function name uses the compact token `20261216082548` followed by `4718`, while the returned string is hyphenated as `20261216-082548-4718`. Scope: In scope: the one function and its test, in the two files named above. Out of scope: any other change to this repo, including edits to existing functions, other files, or module and dependency changes. Acceptance Criteria: SC-001: `HelloE2E202612160825484718()` returns exactly `e2e-cross-repo-spawn-20261216-082548-4718`. SC-002: `go build ./...` and `go test ./...` pass in this repo, including the new test. SC-003: The change is merged to this repo's default branch."

## Background

`handarbeit/fabrik-test-gamma` (parent issue fabrik-test-gamma#3240) needs to call a new exported greeting function from this repo's `pkg/greeting` package. The function does not exist yet, and gamma cannot import it until it does, so this change must land first.

This is an end-to-end regression scenario for on-demand spawn-target repo initialization (#803) and the per-run-unique fixture token (#1308). The function name and returned string both carry a per-run-unique token that a later assertion checks, so they must be used exactly as written.

The function name uses the compact token `20261216082548` followed by `4718`. The returned string is hyphenated as `20261216-082548-4718`.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Gamma can import the new greeting function (Priority: P1)

A developer or automated run in `fabrik-test-gamma` imports `HelloE2E202612160825484718` from this repo's `pkg/greeting` package and receives the expected per-run-unique string.

**Why this priority**: It is the only deliverable of this issue, and the gamma repo is blocked until it lands.

**Independent Test**: Run `go test ./...` in this repo. The new test passes, and calling the function returns `e2e-cross-repo-spawn-20261216-082548-4718`.

**Acceptance Scenarios**:

1. **Given** this repo's default branch with the change merged, **When** `HelloE2E202612160825484718()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-082548-4718`.
2. **Given** the change applied, **When** `go build ./...` and `go test ./...` run, **Then** both succeed, including the new test.

---

### Edge Cases

- The compact token in the function name (`20261216082548` + `4718`) differs in form from the hyphenated token in the returned string (`20261216-082548-4718`). Neither may be "corrected" to match the other.
- Existing greeting functions and tests must remain unchanged.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `pkg/greeting/greeting.go` MUST export a function `HelloE2E202612160825484718() string` that returns exactly the string `e2e-cross-repo-spawn-20261216-082548-4718`.
- **FR-002**: `pkg/greeting/greeting_test.go` MUST contain a test for that function that passes and asserts the exact returned string.
- **FR-003**: The function name and string literal MUST be used verbatim. They must not be renamed, regenerated, "corrected" or substituted.
- **FR-004**: The new function and test MUST follow the style of the existing functions and tests in the same files, including naming, comments and test structure.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `HelloE2E202612160825484718()` returns exactly `e2e-cross-repo-spawn-20261216-082548-4718`.
- **SC-002**: `go build ./...` and `go test ./...` pass in this repo, including the new test.
- **SC-003**: The change is merged to this repo's default branch.

## Assumptions

- The existing functions and tests in `pkg/greeting` provide a consistent style to follow (one exported function per token, with a matching test).
- The default branch is `main`.

## Out of Scope *(optional)*

- Any change to this repo beyond the one function and its test in the two named files.
- Edits to existing functions, other files, or module and dependency changes.
- The gamma repo's use of the function, which is tracked in the parent issue.
