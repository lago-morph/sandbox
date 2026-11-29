# ADR: Username-only sign-in with explicit create for evaluation clones

- **ID**: ADR-adbd589d34
- **Status**: Draft (not yet adopted to docs/adr/)
- **Date**: 2026-11-29
- **Source retrospective**: ../2026-11-29-13.md
- **PRs covered**: #9 (second commit `2fa511c`)

## Context

The conference-planner clone spec (`test-spec/spec.md`) exists to compare AI build methods: several agents implement the same app on different stacks, and an evaluator runs the same acceptance suite against each.

The original app signed users in with OAuth (Google, plus a Cloudflare account restricted by membership). The first spec draft kept that, made generic: any OAuth/OIDC provider, PKCE, an allowlist policy, a fake identity provider for tests. That cost a lot:
- about 19 auth tests;
- a sign-in error page;
- per-provider configuration;
- redirect-URI registration and real test accounts for every holdout run;
- a known problem that real providers block automated sign-in.

The owner: "having no authentication to have to worry about is going to make testing a lot easier… obviously not what you would do in a real application."

## Decision

Clones built from the conference-planner spec sign users in by username alone, with no password or identity provider, and require an explicit Create confirmation before a new username is created.

Details (`spec.md` §6.8, §9.8):
- A username is trimmed and lowercased, and must match `^[a-z0-9][a-z0-9._-]{1,31}$`.
- `POST /auth/signin` either signs the user in or returns `{"status":"unknown"}` without creating anything.
- `POST /auth/register` creates the user. It is idempotent and race-safe.
- The client shows "There's no user called “x” yet. Create it, or go back if that was a typo?" with `Create “x”` and `Back`. Back keeps the typed text selected.
- Session cookies, the Origin (CSRF) check, the 5-minute export tokens and the admin list (of usernames) are kept.

## Alternatives considered

- **Generic OAuth/OIDC with a fake identity provider for tests** (the first draft). Rejected: heavy to build, and every holdout run needs real credentials and redirect registration. Real providers frustrate automation.
- **Sign in by just typing a name, creating unknown names automatically.** Rejected by the owner's own design: a typo must not silently create a second, empty account. Hence the explicit Create or Back.
- **Username plus password.** Rejected: it adds a credential store and reset flows, and protects nothing that matters in an evaluation app.

## Consequences

- **Easier:**
  - every end-to-end scenario is fully automatable;
  - the evaluator needs no accounts and no provider setup;
  - the spec lost a sign-in error page and all provider configuration;
  - isolation tests just use two names.
- **Harder or accepted:**
  - there is no authentication: anyone can sign in as anyone, and usernames can be enumerated;
  - deployments must not hold sensitive data, and the UI tells people not to use an email or real name (`spec.md` §11.1).
- The design must be revisited if the spec is ever reused for a real, public deployment.

## References

- [`../2026-11-29-13.md`](../2026-11-29-13.md) — the source retrospective (Phase 4).
- [`./SKILL-SPEC-254b6449fe-behavioral-clone-spec-extraction.md`](./SKILL-SPEC-254b6449fe-behavioral-clone-spec-extraction.md) — the method that produced the spec.
- `test-spec/spec.md` §6.8, §9.8, §11.1; `test-spec/ui-spec.md` §U3. PR #9.
