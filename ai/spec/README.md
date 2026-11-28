# Conference Planner: Clone Specification Package

This package specifies the **KubeCon NA 2026 planner** web application as observable behaviour, independent of any technology. It is meant for building clones on different stacks and comparing them. Possible stacks include Rails with SQL Server, a serverless function with a key-value store, or a local Node or Python server; the front end may be TypeScript, plain JavaScript or WASM.

It was derived from the original implementation in `../../KubeCon/`, minus the email features (nightly summaries, inbound mail forwarding) and minus platform-specific details. OAuth sign-in was **replaced** with a username-only sign-in (no password; unknown names need an explicit Create or Back), because the package is meant for comparing AI build methods and real authentication would only get in the way. Nothing here depends on that implementation. It refers only to the test data and screenshots in this folder.

## Contents

| Path | For | What |
|---|---|---|
| `spec.md` | builder + evaluator | Intent, domain model, components and interface contracts, HTTP API, error semantics, state machines and algorithms, security, configuration and credentials handoff, process (TDD) |
| `ui-spec.md` | builder + evaluator | Screens, visual tokens, copy catalogue, interactions, accessibility names and test hooks, screenshot index |
| `integration-tests.md` | builder | 192 component and integration tests by ID, written first (red → green) |
| `synthetic-e2e.md` | builder | 25 whole-system scenarios against frozen feeds, run before handoff |
| `holdout-e2e.md` | **evaluator only** | **Not in this folder.** The holdout acceptance suite is kept separately and only the evaluator gets it. |
| `testdata/` | both | Frozen real Sessionize feeds plus golden expected outputs and checksums |
| `screenshots/` | both | 23 reference captures of the original app (iPhone 13 emulation, plus desktop and dark mode) and 3 mockups of the new username sign-in |

## How to use it

1. **Give the builder** this folder. It already excludes the holdout suite. The builder works test-first through `integration-tests.md`, then `synthetic-e2e.md`, and delivers the handoff artifacts of spec §12.2 (`.env.example`, `HANDOFF.md`, a local mode with frozen feeds and a fixed clock).
2. **The evaluator**, who has the holdout suite separately, follows its Part A: deploy using the builder's `HANDOFF.md` (the app creates its own signing key; no secrets are handed over), pick test usernames, and host `testdata/feeds` for frozen mode. Then the evaluator runs the scenarios and reports PASS, FAIL or BLOCKED per Part C.

## Notes on how this package was produced

- The feeds were captured on 2026-11-28 03:22 UTC. The golden values were computed by running the original application's parser, merger and layout code on exactly these files.
- The screenshots were captured from the original app running locally against the same data, with the browser clock fixed at Tue 10 Nov 2026 10:00 Salt Lake City time. The email-summaries bell (out of scope) was hidden during capture. The sign-in screenshots (`01`, `01b`, `01c`) are mockups rendered with the original stylesheet, because the original app had no username sign-in.
- The original app's own test suite had 9 time-dependent failures once real time passed its hard-coded dates. That is why spec §6.1 requires an injectable clock everywhere.
