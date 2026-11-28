# Conference Planner: Clone Specification Package

This package specifies the **KubeCon NA 2026 planner** web application as observable behaviour, independent of any technology. It is meant for building clones on different stacks and comparing them. Possible stacks include Rails with SQL Server, a serverless function with a key-value store, or a local Node or Python server; the front end may be TypeScript, plain JavaScript or WASM.

It was derived from the original implementation in `../KubeCon/`, minus the email features (nightly summaries, inbound mail forwarding) and minus platform-specific details. Nothing here depends on that implementation. It refers only to the test data and screenshots in this folder.

## Contents

| Path | For | What |
|---|---|---|
| `spec.md` | builder + evaluator | Intent, domain model, components and interface contracts, HTTP API, error semantics, state machines and algorithms, security, configuration and credentials handoff, process (TDD) |
| `ui-spec.md` | builder + evaluator | Screens, visual tokens, copy catalogue, interactions, accessibility names and test hooks, screenshot index |
| `integration-tests.md` | builder | 184 component and integration tests by ID, written first (red → green) |
| `synthetic-e2e.md` | builder | 25 whole-system scenarios with a fake identity provider and frozen feeds, run before handoff |
| `holdout-e2e.md` | **evaluator only** | Pre-flight checks plus 28 acceptance scenarios with real credentials, real provider sign-in, and live and frozen feeds |
| `testdata/` | both | Frozen real Sessionize feeds plus golden expected outputs and checksums |
| `screenshots/` | both | 25 reference screenshots of the original app (iPhone 13 emulation, plus desktop and dark mode) |

## How to use it

1. **Give the builder** everything except `holdout-e2e.md`. The builder works test-first through `integration-tests.md`, then `synthetic-e2e.md`, and delivers the handoff artifacts of spec §12.2 (`.env.example`, `HANDOFF.md`, a local mode with fakes).
2. **The evaluator** follows `holdout-e2e.md` Part A: register redirect URIs, supply OAuth credentials, the token secret and test accounts through the mechanism in the builder's `HANDOFF.md`, and host `testdata/feeds` for frozen mode. Then the evaluator runs the scenarios and reports PASS, FAIL or BLOCKED per Part C.

## Notes on how this package was produced

- The feeds were captured on 2026-11-28 03:22 UTC. The golden values were computed by running the original application's parser, merger and layout code on exactly these files.
- The screenshots were captured from the original app running locally against the same data, with the browser clock fixed at Tue 10 Nov 2026 10:00 Salt Lake City time. The email-summaries bell (out of scope) was hidden during capture.
- The original app's own test suite had 9 time-dependent failures once real time passed its hard-coded dates. That is why spec §6.1 requires an injectable clock everywhere.
