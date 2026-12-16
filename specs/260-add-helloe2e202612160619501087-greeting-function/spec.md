# Feature Specification: Add `HelloE2E202612160619501087` to the greeting package

**Feature Branch**: `fabrik/issue-260`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "The greeting package at `pkg/greeting` needs one more exported function whose return value carries a per-run-unique token. A downstream repo (`handarbeit/fabrik-test-gamma`) will import and call this function, and it cannot build until this change has landed on this repo's default branch. This issue is the first half of an end-to-end cross-repo spawn test. Use the function name and string literal below exactly as written. Do not alter, regenerate or paraphrase them. Add an exported function `HelloE2E202612160619501087() string` to `pkg/greeting/greeting.go` that returns exactly the string `e2e-cross-repo-spawn-20261216-061950-1087`, with a test in `pkg/greeting/greeting_test.go` following the pattern of the existing per-function tests. Place the new function after the most recent `HelloE2E…` function; it is a one-line function returning a literal, like its neighbours."

## Background

The greeting package holds a series of exported functions, each returning a run-unique token for an end-to-end cross-repo spawn test. The downstream repo `handarbeit/fabrik-test-gamma` (spawned from its issue #3152) imports and calls the new function, so it cannot build until this change is on this repo's default branch (`main`). This issue is therefore the upstream half of the scenario and must merge first.

The per-run-unique token is baked into both the function name and the returned literal on purpose. The scenario's final assertion checks for this exact text in this repo, so neither may be altered, regenerated or paraphrased.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Downstream repo can consume the new greeting token (Priority: P1)

A consumer of the greeting package (the downstream repo in the cross-repo spawn scenario) calls `HelloE2E202612160619501087()` and receives the run-unique token string.

**Why this priority**: It is the whole purpose of the issue. The downstream repo's build is blocked until it lands.

**Independent Test**: Call `HelloE2E202612160619501087()` and compare the result to `e2e-cross-repo-spawn-20261216-061950-1087`. The new unit test does this, and the package builds and tests pass.

**Acceptance Scenarios**:

1. **Given** the greeting package on the default branch after merge, **When** `HelloE2E202612160619501087()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-061950-1087`.
2. **Given** the change is applied, **When** the whole module is built and tested, **Then** `go build ./...` and `go test ./...` pass and the new test is among those that run.
3. **Given** the change has merged, **When** the default branch's `pkg/greeting/greeting.go` is inspected, **Then** it contains both `HelloE2E202612160619501087` and `e2e-cross-repo-spawn-20261216-061950-1087`, character for character.

---

### Edge Cases

- The name and literal must match character for character. Any typo, regeneration or paraphrase breaks the downstream build and the scenario's final assertion.
- No other greeting function, `go.mod` or other package may change, so existing behaviour is unaffected.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The greeting package MUST expose an exported function `HelloE2E202612160619501087() string`, defined in `pkg/greeting/greeting.go`.
- **FR-002**: `HelloE2E202612160619501087()` MUST return exactly the string `e2e-cross-repo-spawn-20261216-061950-1087`.
- **FR-003**: A test in `pkg/greeting/greeting_test.go` MUST assert that the function returns exactly `e2e-cross-repo-spawn-20261216-061950-1087`, following the pattern of the existing per-function tests in that file.
- **FR-004**: The new function MUST follow the existing style in `greeting.go`: a one-line function returning a literal, placed after the most recent existing `HelloE2E…` function (currently `HelloE2E202611262151585332`).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Calling `HelloE2E202612160619501087()` returns exactly `e2e-cross-repo-spawn-20261216-061950-1087`.
- **SC-002**: `go build ./...` and `go test ./...` pass, and the new test is among those that run.
- **SC-003**: After merge, the default branch's `pkg/greeting/greeting.go` contains both `HelloE2E202612160619501087` and `e2e-cross-repo-spawn-20261216-061950-1087`, character for character.

## Assumptions

- The most recent `HelloE2E…` function in `greeting.go` is the last function in the file, so "after the most recent" means appending at the end.
- The token in the issue is authoritative and is used as given. It is not regenerated or substituted.
- The default branch is `main`, and the change must merge there before the downstream repo can consume it.

## Out of Scope *(optional)*

- Any change to this repo other than the one function and its test in the two files named above.
- Modifying any other greeting function.
- Changing `go.mod`.
- Touching other packages.
- Any change in the downstream repo (`handarbeit/fabrik-test-gamma`), which is the second half of the scenario.

## Source References *(optional)*

- Spawned by Fabrik from parent issue `handarbeit/fabrik-test-gamma#3152` as a multi-issue decomposition.
