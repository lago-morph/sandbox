# Spec: `behavioral-clone-spec-extraction`

- **ID**: SKILL-SPEC-254b6449fe
- **Source retrospective**: ../2026-11-29-13.md

## Intent

Turn an existing small web application into a self-contained, technology-neutral specification package. The package has:
- a behavioural spec;
- a UI spec with screenshots;
- a test catalogue;
- builder-run end-to-end scenarios;
- a separately kept holdout acceptance suite;
- frozen real test data, with golden outputs computed by the original code.

Different AI build methods can then each implement a clone from the same package and be judged against the same holdout.

The owner runs this as a programme: "evaluate different AI system building methods" on stacks from Rails with SQL Server to Cloudflare, AWS, Azure, a laptop or WASM. In the session that produced the first package, most of the owner's corrections were about method, not content:
- the package pointed at its source;
- the holdout was copied alongside the builder material;
- secrets were handed to the evaluator;
- the copy went to the wrong place and was merged when it should have been untracked;
- products were named where "the app's secret store" was wanted.

The skill encodes the method, so the next extraction starts where this one ended.

## Trigger

- **Direct:** "derive a spec from this app so another agent can build a clone", "make a test spec for evaluating AI build methods", "spec this app independent of framework".
- **Proactive:** the owner asks for intent, contracts, error semantics, state machines, integration tests and end-to-end tests of an existing app.
- **Negative:** don't use when the owner wants documentation of the existing code (that is a code tour), or a spec for a *new* app with no implementation to measure against.

## Inputs

- The source application's directory and its data sources (APIs, feeds, fixtures).
- The owner's scope decisions: features to drop, auth model, which behaviours are normative.
- The destination for the builder package, and the separate destination for the holdout suite.

## Outputs

Two physically separate sets of files.
- **Builder package** (`<dest>/spec/` or as directed):
  - `README.md`, `spec.md`, `ui-spec.md`, `integration-tests.md`, `synthetic-e2e.md`;
  - `testdata/`: frozen inputs, `manifest.json` with SHA-256 checksums, and `expected/` golden outputs;
  - `screenshots/`;
  - `tools/check-independence.sh`.
- **Evaluator-only:** `holdout-e2e.md`, which is never placed with the builder package.

## Workflow

1. **Explain, critique, stop.** Restate the request, give feedback and suggestions (freeze data, injectable clock, ports for external services, stable test hooks, holdout separation, scope), then wait for the owner.
2. **Freeze the data** into `testdata/feeds/`, using `curl` into an empty directory, and write `manifest.json` (capture time, source URL, bytes, sha256).
3. **Compute golden outputs by running the source's own logic** on the frozen data. For TypeScript: `esbuild src/x.ts --format=esm --outfile=/tmp/x.mjs` and import it in a Node script kept outside the data directory. Write `expected/*.json`. Every number later quoted in any document comes from these files or from a script, never from memory.
4. **Run the original test suite.** Failures caused by real time passing are the evidence for a mandatory injectable clock.
5. **Write `spec.md`**, technology-neutral:
   - intent and non-goals;
   - glossary and a configuration profile (all constants in one table);
   - domain model and component contracts as pseudo-signatures, with ports (Clock, data source, Store, Random);
   - the HTTP API table, an error taxonomy and a propagation matrix;
   - outlines of the state machines and algorithms;
   - security and configuration;
   - a handoff section saying what the builder delivers and that the app creates its own secrets in "the app's secret store", with no products named;
   - a TDD red-green guideline (brief; it is a guideline).
6. **Write `ui-spec.md`**:
   - colour tokens;
   - each screen;
   - a copy catalogue of every user-visible string;
   - roles and accessible names first, then a minimal required `data-testid` list;
   - a screenshot index.
7. **Capture screenshots** (see `headless-browser-on-sandbox-host`) with a fixed browser clock and a mobile device profile. Hide features that are out of scope. For screens that changed, render mockups with the original stylesheet and label them only as screenshots, without explaining their origin.
8. **Write `integration-tests.md`**: test IDs per component (`IT-<AREA>-NN`) in Given/When/Then form, using the golden values.
9. **Write `synthetic-e2e.md`** (builder-run, local, frozen data) and `holdout-e2e.md`. The holdout uses different sessions, terms and paths from the synthetic suite, and runs against a real deployment with live connections. Its setup must need no secrets from anyone.
10. **Verify the numbers:** re-compute every number quoted in the test documents with a script against `expected/`, and fix any mismatch.
11. **Run the independence check** on the builder package:
    `grep -rniE "<source-repo>|<source-folder>/|original (app|application|implementation)|holdout-e2e" <pkg>`
    This must return nothing except the README's "holdout is kept separately" line. Hand over nothing until it is clean.
12. **Deliver exactly as told.** If the owner says "copy into `~/src/<repo>/<dir>`, untracked", copy files into that directory and stop: no worktree, no branch, no commit, no PR. PRs only when asked, and merges only when asked *for that change*.

## Concrete examples

### Example 1: KubeCon NA 2026 planner (first run)

**Source:** `KubeCon/` (a Cloudflare Worker with D1, four Sessionize feeds).
- **Data:** the frozen feeds were 1.99/0.80/0.12/0.03 MB. The golden values were computed with the bundled `importer.ts`: 857 merged sessions (886 parsed, minus 14 duplicate ids, 11 umbrella placeholders and 4 co-located registration duplicates).
- **Clock:** 9 of the original tests failed after the event dates passed, so the spec requires an injected clock.
- **Scope decisions:** email out; OAuth replaced by username-only sign-in with an explicit Create or Back step; the signing key generated by the app.
- **Output:** 192 integration tests, 25 synthetic scenarios, 28 holdout scenarios, and 25 screenshots plus 3 mockups.
- **Mistake to avoid:** the builder copy's README said "derived from … `KubeCon/` in `lago-morph/sandbox`". Step 11 would have caught it.

### Example 2: re-running for a revised scope

When the owner changed the auth model mid-way, edits were applied with Python scripts. Each script is a list of `(old, new)` pairs, each pair guarded by `assert old in text`. Every affected document (spec, UI spec, tests, both end-to-end suites, README) was then grepped for leftover terms: `oauth|provider|email|callback|PKCE`. That pattern extends to any scope change.

## Anti-patterns

- **Pointing the builder package at the source implementation**, even with a disclaimer.
- **Putting the holdout suite in the same folder or repo the builder reads.**
- **Writing counts from memory.** 4 were wrong in the first run.
- **Naming secret-store products** or making the evaluator supply secrets.
- **Carrying "merge it" from one change to a different request**, or creating worktrees or PRs for a "copy into" request.

## Acceptance criteria

- [ ] The builder package passes the independence grep (step 11) with only the expected README line.
- [ ] Every number in the test documents matches a script run against `expected/`.
- [ ] `manifest.json` checksums match the files.
- [ ] The holdout suite needs no secrets and is absent from the builder package.
- [ ] The delivery matches the owner's exact instruction: location, tracked or untracked, PR or not.

## Files this skill creates / modifies

- `<pkg>/README.md`, `spec.md`, `ui-spec.md`, `integration-tests.md`, `synthetic-e2e.md` — the builder documents.
- `<pkg>/testdata/**`, `<pkg>/screenshots/**` — data and visuals.
- `<pkg>/tools/check-independence.sh` — the step-11 grep, as a script.
- `<evaluator-location>/holdout-e2e.md` — the evaluator-only suite.
