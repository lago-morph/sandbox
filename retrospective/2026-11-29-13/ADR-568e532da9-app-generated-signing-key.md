# ADR: App-generated token signing key in an implementer-chosen secret store

- **ID**: ADR-568e532da9
- **Status**: Draft (not yet adopted to docs/adr/)
- **Date**: 2026-11-29
- **Source retrospective**: ../2026-11-29-13.md
- **PRs covered**: #10, #11

## Context

After sign-in became username-only, the clone spec had one secret left: `PLANNER_TOKEN_SECRET`, the HMAC key that signs session cookies and the 5-minute export (download) links. The spec required the evaluator to generate the key and supply it at deploy time, and required the app to refuse to start without it.

The owner challenged both points:
- "Shouldn't it be in the spec that when the application is deployed, it checks its secrets store, and if it doesn't exist it generates it?"
- "Why does an evaluator need it? The evaluator can log in as a user and get a download link."

The evaluator never uses the key directly. Making them handle it only adds a step where a secret can leak.

A follow-up instruction set the abstraction level: "just say the app's secret store. Let the implementer determine what the secret store is … don't specify here in the spec."

## Decision

The application creates its own token signing key on first deploy or start if none exists, and stores it in a secret store of the implementer's choosing outside the repository. Nobody hands secrets to the evaluator.

Rules (`spec.md` §12.3):
- An existing key of at least 32 bytes is used.
- If the key is absent, the app generates one with a cryptographically secure random source, stores it, and logs "generated" without the value.
- If the key is present but too short or unreadable, the app refuses to start, naming the variable. It never silently replaces the key.
- Generation is create-if-absent and race-safe: every instance ends up with one key.
- The key persists across restarts and redeploys.
- Rotation means deleting the key and restarting.
- The key is never logged, returned or committed.
- `HANDOFF.md` names the store and the rotation procedure.

## Alternatives considered

- **The evaluator generates and supplies the key** (the first draft). Rejected: the evaluator has no use for it, and it adds a handling and leak step and a pre-flight failure mode.
- **A default key committed in config.** Rejected: anyone with repo access could forge tokens.
- **Name specific stores in the spec** (Workers secrets, AWS Secrets Manager, Key Vault, a `0600` file). Rejected by the owner: the spec stays technology-neutral, and the choice belongs to the implementer.
- **Generate a fresh key on every start.** Rejected: every restart would sign everyone out and break outstanding links.

## Consequences

- **Easier:** zero-secret handoff, and deployment is one command. The holdout pre-flight (PF-3) now checks two things:
  - the key exists after a first deploy;
  - a signed-in user stays signed in after a redeploy.
- **Harder:** each implementation must solve create-if-absent on its platform, sometimes in the deploy step when the running code can't write secrets. 8 `IT-KEY` tests cover this.
- **Accepted:** the app needs write access to its own secret store, at least once.

## References

- [`../2026-11-29-13.md`](../2026-11-29-13.md) — the source retrospective (Phase 5).
- [`./ADR-adbd589d34-username-only-sign-in.md`](./ADR-adbd589d34-username-only-sign-in.md) — why this is the only secret left.
- `test-spec/spec.md` §6.7, §12.1–§12.4; `test-spec/integration-tests.md` §18. PRs #10, #11.
