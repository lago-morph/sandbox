# ADR: Builder package excludes the holdout suite and refers to nothing outside itself

- **ID**: ADR-7fc8b93b92
- **Status**: Draft (not yet adopted to docs/adr/)
- **Date**: 2026-11-29
- **Source retrospective**: ../2026-11-29-13.md
- **PRs covered**: #9, #12, #13; lago-morph/cloud-app-test #1–#4

## Context

The clone spec measures how well an AI build method implements an app from a spec. Two leaks would invalidate the measurement:
- **Seeing the acceptance tests.** The builder could tune to known tests instead of implementing behaviour.
- **Seeing the original implementation.** The builder could port the code instead of implementing the spec.

The owner agreed early to keep the end-to-end acceptance scenarios "separate from the builder". They also asked for synthetic end-to-end tests the builder *does* run, "to actually test that multiple units work together prior to running the holdout tests".

When the package was copied for a builder (finally to `~/src/cloud-app-test/ai/spec`), the copy's README said "derived from the original implementation in the `KubeCon/` folder of the `lago-morph/sandbox` repository". The owner: "Don't … point to [KubeCon]. This is supposed to be an independent test."

## Decision

The builder receives a self-contained spec package with no holdout acceptance tests and no reference to the source implementation. The evaluator alone holds the holdout suite and runs it against the real deployment.

What this means in practice:
- **Builder package:** `README.md`, `spec.md`, `ui-spec.md`, `integration-tests.md` (192 IDs), `synthetic-e2e.md` (25 scenarios), `testdata/` and `screenshots/`. Nothing in it names the source repo, its folder, or "the original application". The README says only that the holdout is kept separately.
- **Holdout suite:** `holdout-e2e.md` uses different sessions, search terms, usernames and paths from the synthetic suite. It runs against a deployed instance with live connections.
- **Neutral data:** the test data (frozen feeds plus golden outputs) is shared. It is neutral input, not the implementation.

## Alternatives considered

- **One package containing everything, with "evaluator only" labels.** Rejected: labels don't stop an agent reading a file. The source package in `test-spec/` still has this shape, and it is not given to builders.
- **Mentioning the source "for context" with a disclaimer.** Rejected: a disclaimer does not stop an agent looking at the code. The owner rejected this explicitly.
- **No builder-visible end-to-end tests.** Rejected by the owner: builders need whole-system checks before the holdout run.

## Consequences

- **Easier:** clean comparisons between build methods. Holdout results reflect implementation of the spec, not test-fitting or porting.
- **Harder:** two copies must be kept in sync (`test-spec/` with the holdout, and the builder copy without it). An independence check (a grep for the source repo, folder, "original" and the holdout file name) should run before every hand-off.
- **Accepted:**
  - golden values were computed by the original code, which the package doesn't disclose;
  - the screenshots come from the original app, with out-of-scope UI hidden and changed screens mocked up.

## References

- [`../2026-11-29-13.md`](../2026-11-29-13.md) — the source retrospective (Phases 1, 6).
- [`./SKILL-SPEC-254b6449fe-behavioral-clone-spec-extraction.md`](./SKILL-SPEC-254b6449fe-behavioral-clone-spec-extraction.md) — steps 9 and 11 encode this decision.
- `test-spec/README.md`, `test-spec/holdout-e2e.md`; `cloud-app-test/ai/spec/README.md`. PRs #9, #12, #13; cloud-app-test #1–#4.
