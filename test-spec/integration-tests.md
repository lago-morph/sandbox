# Conference Planner: Component and Integration Test Catalogue

Companion to `spec.md`. Every test here MUST exist in the implementation's test suite under its ID (for example a test named `IT-PAR-07 colocated special track`). Following `spec.md` §14, write each test **before** the code it covers, watch it fail (red), then make it pass (green).

Tests are written as **Given / When / Then** in technology-neutral language. "Response" means an HTTP response from the running server (in-process or on a local port). "Store" means the real store implementation, pointed at a throwaway instance or reset between tests; mocking the store is allowed only in pure component tests.

---

## 0. Shared fixtures and harness

| Fixture | Definition |
|---|---|
| **T0** | Fixed clock `2026-11-10T17:00:00.000Z` (Tue 10 Nov, 10:00 conference time) unless a test says otherwise. |
| **FEEDS** | The four frozen feeds in `testdata/feeds/` (checksums in `testdata/manifest.json`). |
| **FEED-SERVER** | A local static HTTP server serving FEEDS at `/<code>/view/All` (codes from spec §3), with per-test switches to: return status N for one kind, delay past the timeout, return non-JSON, or return `{}`. The app is configured with `PLANNER_FEED_BASE_URL` pointing at it. |
| **MINI** | Small hand-written feeds the tests build in code to exercise one rule at a time. Each test describes only the relevant fields; every other array is empty. |
| **GOLDEN** | `testdata/expected/golden.json`, `sessions.normalized.json`, `layout-reference.json`. |
| **SIGNIN** | A test helper that signs in through the real endpoints: `POST /auth/signin` with `{"username": X}` and, if the answer is `unknown`, `POST /auth/register`. It returns the session cookie. |
| **USER A / USER B** | Users `alice` and `bob`, created at T0 through SIGNIN (or minted directly with the token service plus a user record in the store). |
| **ORIGIN** | The configured `PLANNER_PUBLIC_ORIGIN`. State-changing requests in tests send `Origin: ORIGIN` unless the test is about the origin check. |
| **SEEDED** | The store after one successful import of FEEDS (857 sessions). |

The reference sessions used repeatedly:

| Id | What it is |
|---|---|
| `1302801` | Tue 09:00–09:31 `Welcome + Opening Remarks`, Keynote Sessions |
| `1233585` | Tue 11:30–12:00, AI Inference + Agentic, has slides |
| `1250326` | Tue 11:30–12:50, 📚 Tutorials, has slides |
| `1294771` | Tue 11:30–12:50, 🚨 Contribfest |
| `1205589` | Tue 14:50–15:20, has slides |
| `1239823` | Tue 14:50–15:20 `Tracing at Scale: Running a 16 Billion Spans/Hour Pipeline at Nubank`, Observability, has slides |
| `1269558` | Mon 09:10–09:35 `Flux After 10 Years: GitOps for Humans and Agents`, colocated, event `FluxCon`, format `Breakout Session` |
| `1340051` | Wed 19:00 → Thu 00:00, crosses midnight |

---

## 1. Clock (`IT-CLK`)

| ID | Given / When / Then |
|---|---|
| IT-CLK-01 | Given test hooks enabled and `PLANNER_TEST_NOW=2026-11-10T17:00:00Z`, when an import runs, then `lastImportAt` is `2026-11-10T17:00:00.000Z`. |
| IT-CLK-02 | Given test hooks **disabled** and `PLANNER_TEST_NOW` set, when an import runs, then `lastImportAt` is the real current time (within 5 s), not the configured value. |
| IT-CLK-03 | Every time-dependent component (tokens, usage, notices, export, admin "as of") accepts an injected clock. Tests in sections 6–11 rely on it; this test asserts, for example, that a token signed at T0 with a 300 s TTL verifies at T0+299 s and fails at T0+301 s. |

## 2. Feed source (`IT-FEED`)

| ID | Given / When / Then |
|---|---|
| IT-FEED-01 | Given FEED-SERVER, when `fetchAllFeeds()` runs, then it returns four raw objects whose `sessions` lengths are main 603, colocated 229, maintainer 40, sponsor 14. |
| IT-FEED-02 | It requests exactly the four URLs `<base>/svi82w6c/view/All`, `<base>/ayajbd6b/view/All`, `<base>/qtujim6y/view/All`, `<base>/etvmcsmr/view/All`, each with `Accept: application/json`. |
| IT-FEED-03 | The requests are concurrent: with FEED-SERVER delaying every response by 1 s, the whole call takes less than 2 s. |
| IT-FEED-04 | Given `colocated` returns 503, then it fails with exactly `Feed "colocated" failed: HTTP 503`. |
| IT-FEED-05 | Given `maintainer` never responds, then it fails within 20 s ± 2 s with a message starting `Feed "maintainer" failed: `. Run this with a shortened timeout if the implementation makes it configurable for tests; the default MUST be 20 s. |
| IT-FEED-06 | Given `sponsor` returns `text/html` garbage with status 200, then it fails with a message starting `Feed "sponsor" failed: `. |
| IT-FEED-07 | Given the connection to FEED-SERVER is refused, then it fails with a message starting `Feed "main" failed: ` (or whichever kind is attempted first; the message names a kind). |

## 3. Parser (`IT-PAR`)

| ID | Given / When / Then |
|---|---|
| IT-PAR-01 | **Golden:** parsing each of FEEDS gives 603 / 229 / 40 / 14 sessions. Merging them and comparing the result field by field with `sessions.normalized.json` gives exact equality (all 857 records, same order). |
| IT-PAR-02 | Given `{}`, `null`, `[]`, or an object missing any of `sessions, speakers, questions, categories, rooms` (one case per missing key), then it throws `Feed "main": unexpected JSON shape` (for kind main). |
| IT-PAR-03 | Given a session with `startsAt: "2026-11-10 09:00"` (a space instead of `T`), or `endsAt: null`, or `startsAt: "2026-11-10T09:00:00Z"` (with an offset), then that session is skipped and the others are kept. `2026-11-10T09:00` (no seconds) is accepted. |
| IT-PAR-04 | `day` is the first 10 characters of `startsAt`; `startsAt` and `endsAt` are preserved verbatim. |
| IT-PAR-05 | Speaker name: given `fullName: " Ada Lovelace "`, then the name is `Ada Lovelace`. Given no `fullName` and `firstName: "Ada", lastName: "L"`, then the name is `Ada L`. |
| IT-PAR-06 | Speaker company and title: (a) with a Company answer `ACME` and a Speaker Title answer `CTO`, the title is `CTO`. (b) With no company, tagLine `Hacker`, and Speaker Title `CTO`, the title is `Hacker`. (c) With no company and an empty tagLine, the title is `CTO`. (d) A whitespace-only Company answer is treated as no company. |
| IT-PAR-07 | colocated: category `All Sessions` items `☕ Breaks` → track `Breaks`, events `[]`. Items `FluxCon` and `ArgoCon` → track `CNCF-hosted Co-located Events`, events `["FluxCon","ArgoCon"]`. Items `🎉 Experiences` and `FluxCon` → track `Experiences`, events `["FluxCon"]`. A `Session format` item `🎤 Breakout Session` → format `Breakout Session`; no such item → `null`. |
| IT-PAR-08 | maintainer: any session → track `Maintainer Summit`, events `["CNCF Maintainer Summit"]`, format = the first `Session Category` item name, or `null`. |
| IT-PAR-09 | main and sponsor: track = the first `All Sessions` item **unstripped** (`🚨 Contribfest` stays as is). No item → `Other`. events `[]`, format `null`. |
| IT-PAR-10 | speakerText: speakers [Ada (ACME), Bob (no company)] → `Ada (ACME), Bob`. An unknown speaker id in the session is dropped. Speaker order follows the session's `speakers` array. |
| IT-PAR-11 | room: `roomId` null → `""`; an unknown `roomId` → `""`; known → the room name. description: null → `""`. |
| IT-PAR-12 | `httpsUrl`: `" https://x.test/a "` → `https://x.test/a`; `http://x.test` → `""`; `javascript:alert(1)` → `""`; `//x.test` → `""`; `https:` (no host) → `""`; `42` → `""`; `null` → `""`. |
| IT-PAR-13 | Links: a session with answers for Presentation Slides (https), GitHub Repository (http), Website (https), with `recordingUrl` https and `liveUrl` https → `links` has keys exactly `["Slides","Recording","Live stream","Website"]` in that order. `slidesUrl` and `recordingUrl` are set. GitHub is omitted because it is not https. |
| IT-PAR-14 | Questions are matched by **trimmed** title: a question titled `" Presentation Slides "` still counts as slides. |
| IT-PAR-15 | `stripLead`: `"☕ Breaks"` → `"Breaks"`, `"⚡ Lightning Talks"` → `"Lightning Talks"`, `"123 Go"` → `"123 Go"`, `"Élan"` → `"Élan"`, `"🎉"` → `""`. |
| IT-PAR-16 | Golden spot checks from SEEDED-equivalent output: `1269558` has source `colocated`, track `CNCF-hosted Co-located Events`, events `["FluxCon"]`, format `Breakout Session`, speakerText `Stefan Prodan (ControlPlane)`. `1239823` has a non-empty `slidesUrl` starting `https://`. |

## 4. Merger (`IT-MRG`)

| ID | Given / When / Then |
|---|---|
| IT-MRG-01 | **Golden:** the parsed FEEDS merge to 857 sessions; per source main 592, colocated 225, maintainer 40, sponsor 0; the first ids are `1304040, 1304069, 1318418` and the last ids are `1289733, 1289734, 1375121`. |
| IT-MRG-02 | De-duplication priority: the same id in sponsor and main → the main version is kept, whatever order the input map is in. Same id in colocated and maintainer → colocated is kept. |
| IT-MRG-03 | Umbrella removal: a main session with track `CNCF-hosted Co-located Events` is removed when the colocated input is non-empty, and **kept** when the colocated input is empty or missing. |
| IT-MRG-04 | Registration duplicates: a colocated `Registration` session is removed when main has any `Registration` session, and kept otherwise. A main `Registration` session is never removed by this rule. |
| IT-MRG-05 | Order: sessions with equal `startsAt` are ordered by id padded to 12 digits, so `99` sorts before `100`. `startsAt` is compared as a string. |
| IT-MRG-06 | Step order matters: de-duplication happens before umbrella removal. If main and colocated share an id and the main copy is an umbrella, the main copy wins de-duplication and is then removed, so neither appears. |
| IT-MRG-07 | Golden counts: 872 after de-duplication, 11 umbrella sessions removed, 4 registration sessions removed. Assert through instrumentation or by recomputing from the parsed inputs. |

## 5. Store and importer (`IT-IMP`)

| ID | Given / When / Then |
|---|---|
| IT-IMP-01 | Given an empty store and FEED-SERVER, when `runImport` runs at T0, then the result is `{added:857, updated:0, removed:0, total:857}`, `lastImportAt` = T0, and `listSessions()` has 857 entries in golden order. |
| IT-IMP-02 | Given SEEDED, when `runImport` runs again on identical feeds, then the result is `{0,0,0,857}` and `lastImportAt` advances to the new clock time. |
| IT-IMP-03 | Given SEEDED, when FEED-SERVER serves main with the title of `1302801` changed, then the result is `{0,1,0,857}` and `getSession("1302801").title` is the new title. |
| IT-IMP-04 | Given SEEDED, when FEED-SERVER serves main with session `1302801` removed and a new session `9999999` (valid times) added, then the result is `{1,0,1,857}`. |
| IT-IMP-05 | Given SEEDED, when one feed fails (503), then `runImport` throws `Feed "<kind>" failed: HTTP 503`, and the store's sessions and `lastImportAt` are **unchanged**. |
| IT-IMP-06 | Given SEEDED, when every feed returns a valid shape but zero valid sessions, then `runImport` throws `Import produced 0 sessions; keeping the stored schedule` and the store is unchanged. |
| IT-IMP-07 | Given SEEDED and selections for USER A on `1302801` (favorite) and `1239823` (interested), when an import removes `1302801`, then both selection rows still exist unchanged. |
| IT-IMP-08 | A change only in `links` (for example a new Website answer) counts as `updated`. A change only in the order of question answers that produces identical `links` does **not**. |
| IT-IMP-09 | `getSession` returns the full §4.2 record, including `speakers` as objects and `links` as an object, equal to the golden record. |
| IT-IMP-10 | `listSessions` returns the summaries with `hasSlides` = (slidesUrl non-empty). On the golden data, 301 summaries have `hasSlides: true`. |
| IT-IMP-11 | `lastImportResult` is stored and equals the returned result. |

## 6. Scheduled refresh (`IT-REF`)

| ID | Given / When / Then |
|---|---|
| IT-REF-01 | Given an empty store, when `scheduledRefresh(T0)` is invoked directly, then the store has 857 sessions. |
| IT-REF-02 | Given a window `FROM=2026-11-13`, `UNTIL=2026-11-19`, when invoked at T0 (Nov 10), then it returns `skipped` and FEED-SERVER saw no requests. |
| IT-REF-03 | Given a feed fails, when invoked, then it does not throw, it returns an outcome starting with `refresh failed`, and the store is unchanged. |
| IT-REF-04 | Given `PLANNER_REFRESH_CRON=off`, then no schedule is registered (inspect through the implementation's scheduler registry or startup logs). |

## 7. Token service (`IT-TOK`)

| ID | Given / When / Then |
|---|---|
| IT-TOK-01 | Signing a `session` token and verifying it with the same type at T0 returns the claims. |
| IT-TOK-02 | Expiry: TTL 300 s, signed at T0 → valid at T0+299 s, null at T0+301 s. |
| IT-TOK-03 | Type confusion: a `session` token verified as `export` → null; `export` as `session` → null; a token with an unknown `typ` → null. |
| IT-TOK-04 | Tampering: flipping one character of the payload or of the signature, removing the signature, adding a third `.` segment, or sending an empty string → null, without throwing. |
| IT-TOK-05 | A wrong secret → null. An empty configured secret → null for every token. |
| IT-TOK-06 | Non-numeric `exp`, or no `exp` → null. |
| IT-TOK-07 | Tokens contain only `[A-Za-z0-9_.-]`. |
| IT-TOK-08 | A correctly signed session token whose `uid` is not a valid normalized username (for example `Alice` or `a b`) → `currentUser` is null. A valid session token for a user that does not exist in the store → null. |

## 8. Users and sign-in (`IT-AUTH`)

All POSTs send `Origin: ORIGIN` and `Content-Type: application/json` unless a test says otherwise. "Fresh store" means no users.

| ID | Given / When / Then |
|---|---|
| IT-AUTH-01 | `normalize`: `" Alice "` → `alice`; `"BOB.Smith-2"` → `bob.smith-2`; `"\talice\n"` → `alice`. |
| IT-AUTH-02 | `isValid` accepts `ab`, `a1`, `alice`, `a.b_c-d`, `0day` and a 32-character name. It rejects `""`, `a` (too short), a 33-character name, `-alice`, `.alice`, `_alice`, `alice smith`, `alice@example.com`, `élodie`, `al/ice` and `al%ice`. |
| IT-AUTH-03 | Fresh store, `POST /auth/signin {"username":"Alice"}` → 200 `{"status":"unknown","username":"alice"}`, **no** `Set-Cookie`, and no user created. |
| IT-AUTH-04 | Fresh store, `POST /auth/register {"username":" Alice "}` at T0 → 201 `{"status":"created","userId":"alice"}`. The session cookie is set (HttpOnly, SameSite=Lax, Path=/, Max-Age=604800) with `Cache-Control: no-store`. The user `alice` exists with `createdAt = lastSeen = T0`, `visits = 1`, and one activity row. |
| IT-AUTH-05 | After IT-AUTH-04, `GET /api/me` with that cookie → `{"userId":"alice","username":"alice"}`. |
| IT-AUTH-06 | Existing `alice`: `POST /auth/signin {"username":"ALICE"}` → 200 `{"status":"signed-in","userId":"alice"}` + session cookie. No second user is created. |
| IT-AUTH-07 | Existing `alice`: `POST /auth/register {"username":"alice"}` → **200** `{"status":"signed-in","userId":"alice"}` + cookie. `createdAt` is unchanged. |
| IT-AUTH-08 | Race: 10 concurrent `POST /auth/register {"username":"carol"}` → exactly one 201 and nine 200, and exactly one user `carol`. |
| IT-AUTH-09 | Invalid usernames (each rejected value from IT-AUTH-02, a missing `username`, `{"username": 42}`, `{"username": null}`) on both endpoints → 400 `{"error":"Use 2–32 letters, digits, dots, dashes or underscores, starting with a letter or digit."}`, no cookie, no user. |
| IT-AUTH-10 | Body `not json` → 400 `{"error":"invalid JSON body"}`. A 100 KiB body → 413. |
| IT-AUTH-11 | Origin: both endpoints without `Origin`, or with `Origin: https://evil.test` → 403 `{"error":"forbidden"}`, no cookie, no user. |
| IT-AUTH-12 | `GET /auth/signin` and `GET /auth/register` → 404 `Not found`. `GET /auth/whatever` → 404. |
| IT-AUTH-13 | `GET /auth/logout` and `POST /auth/logout` (POST without Origin) → 302 `/` with the session cookie cleared (Max-Age=0). |
| IT-AUTH-14 | Sign-in counts as activity: `alice` created at T0, `POST /auth/signin` as alice at T0+20 min → `visits = 2`. |
| IT-AUTH-15 | A session cookie is valid for 7 days: at T0+604801 s → 401. |
| IT-AUTH-16 | Store reset: after removing the user `alice` from the store, her still-valid cookie → `GET /api/me` 401. |
| IT-AUTH-17 | Case and whitespace variants (`alice`, `Alice`, ` ALICE `) all reach the **same** selections. `alice2` is a different user. |
| IT-AUTH-18 | No enumeration side effects: `POST /auth/signin` for 100 unknown names creates no users and no activity rows. |
| IT-AUTH-19 | The username is stored and returned normalized. A username containing HTML-significant characters cannot exist (rejected by validation), and no response echoes raw input. |

## 9. Request guard and HTTP layer (`IT-GRD`, `IT-HTTP`)

| ID | Given / When / Then |
|---|---|
| IT-GRD-01 | No cookie: `GET /api/me`, `/api/sessions`, `/api/selections`, `/api/notices` and `POST /api/import` (with or without Origin) → 401 `{"error":"unauthorized"}`. |
| IT-GRD-02 | USER A, `PUT /api/selections/1302801` without an `Origin` header → 403 `{"error":"forbidden"}`. With `Origin: https://evil.test` → 403. In both cases, no selection is written and the usage record is **not** updated. |
| IT-GRD-03 | USER A, `GET` with a foreign Origin → allowed (200). |
| IT-GRD-04 | USER A, `GET /api/nope` → 404 `{"error":"not found"}`. `PATCH /api/selections/1302801` (with Origin) → 404. |
| IT-GRD-05 | If the usage store is made to fail (for example by injecting a failing usage component), `GET /api/me` still returns 200. |
| IT-HTTP-01 | Every one of these responses carries the four security headers of spec §11.2 with exactly those values (or a stricter CSP whose `script-src` has no `unsafe-inline`): `/`, a static asset, `/api/me` (401), `/api/sessions` (200), `POST /auth/signin` (200), `/admin`, `/export/bad`, `/healthz`, an unknown path (404). |
| IT-HTTP-02 | JSON API responses have `Content-Type: application/json; charset=utf-8` and `Cache-Control: no-store`. |
| IT-HTTP-03 | `GET /api/sessions/%E0%A4%A` → 404 `{"error":"not found"}` (not 500). `PUT /api/selections/%E0%A4%A` → 404. |
| IT-HTTP-04 | `PUT /api/selections/1302801` with a 100 KiB body → 413 `{"error":"request body too large"}`. |
| IT-HTTP-05 | `GET /healthz` without a cookie → 200 `{"status":"ok"}`. |
| IT-HTTP-06 | A `StoreError` injected into `GET /api/selections` → 500 `{"error":"Something went wrong. Please try again later."}`, and the log contains the real message. |

## 10. Sessions API (`IT-API`)

| ID | Given / When / Then |
|---|---|
| IT-API-01 | **Lazy first import:** empty store, USER A, `GET /api/sessions` → 200, 857 sessions, `lastImportAt` = T0, and FEED-SERVER received four requests. A second `GET` causes no further feed requests. |
| IT-API-02 | Lazy import failure: empty store, main returns 500 → 502 `{"error":"Feed \"main\" failed: HTTP 500"}`. |
| IT-API-03 | Summary shape: each element has exactly `id, source, title, day, startsAt, endsAt, room, track, format, events, speakerText, hasSlides`. There is no `description`, `speakers` or URL fields. |
| IT-API-04 | Order equals the golden order (by `startsAt`, then id). |
| IT-API-05 | `GET /api/sessions/1239823` → 200 with all §4.2 fields, equal to the golden record. |
| IT-API-06 | `GET /api/sessions/0000` → 404 `{"error":"not found"}`. |
| IT-API-07 | `POST /api/import` on SEEDED → 200 `{added:0, updated:0, removed:0, total:857, lastImportAt:<now>}`. |
| IT-API-08 | `POST /api/import` with `sponsor` returning 503 → 502 `{"error":"Feed \"sponsor\" failed: HTTP 503"}`. |
| IT-API-09 | `POST /api/import` with a StoreError injected → 502 `{"error":"Something went wrong. Please try again later."}`. The internal message is not leaked. |
| IT-API-10 | Response size: the `GET /api/sessions` body on SEEDED is < 400 KB uncompressed. |

## 11. Selections (`IT-SEL`)

| ID | Given / When / Then |
|---|---|
| IT-SEL-01 | SEEDED, USER A: `PUT /api/selections/1302801` with body `{"status":"favorite"}` → 204. `GET /api/selections` → `[{"id":"1302801","status":"favorite"}]`. |
| IT-SEL-02 | `PUT` with an empty body → status `favorite`. `PUT` with `{}` → `favorite`. |
| IT-SEL-03 | Changing the status: PUT favorite at T0, PUT interested at T0+1 min → one row with status `interested` and `createdAt` = T0 (verified through ordering: a session first selected after it still sorts after it). |
| IT-SEL-04 | `PUT` with `{"status":"maybe"}` → 400 `status must be favorite or interested`. With `not json` → 400 `invalid JSON body`. |
| IT-SEL-05 | `PUT /api/selections/0000` → 404 `{"error":"unknown session"}`. |
| IT-SEL-06 | `DELETE /api/selections/1302801` → 204 and the row is gone. A second DELETE → 204. DELETE of an id never selected, or an id not in the schedule → 204. |
| IT-SEL-07 | Ordering: select `1205589` at T0, `1302801` at T0+1 s, `1233585` at T0+2 s → GET returns them in that order. |
| IT-SEL-08 | **Isolation:** A selects `1302801` and B selects `1239823`. A's GET has only `1302801` and B's GET has only `1239823`. B's DELETE of `1302801` → 204, and A still has it. |
| IT-SEL-09 | Ids with URL-special characters are percent-decoded once: `PUT /api/selections/1302801%20` → 404 `unknown session` (because `"1302801 "` is not an id), not a match for `1302801`. |
| IT-SEL-10 | Persistence: after restarting the server process (same store), A's selections are intact. |

## 12. Usage and admin (`IT-USE`)

| ID | Given / When / Then |
|---|---|
| IT-USE-01 | A created at T0 (registration) → user record `{createdAt:T0, lastSeen:T0, visits:1}` and one activity row. An API request by A at T0 changes nothing (inside the 60 s throttle). |
| IT-USE-02 | A at T0+30 s → no change to the record and no new activity row. |
| IT-USE-03 | A at T0+5 min → `lastSeen` updated, `visits` still 1, one new activity row (2 total). |
| IT-USE-04 | A at T0+5 min, then T0+21 min (16 min gap) → `visits` = 2. |
| IT-USE-05 | Throttle interaction: requests at T0, T0+59 s and T0+16 min → visits 2 (the gap is measured from T0, the last written `lastSeen`). |
| IT-USE-06 | `POST /api/ping` → 204 and counts as activity, exactly like any other API call. |
| IT-USE-07 | `stats()`: users with visits 1, 3 and 5 → `{registered:3, engaged:2}`. |
| IT-USE-08 | `GET /admin` without a cookie → 200 HTML containing `Sign in required` and a link to `/?next=/admin`. |
| IT-USE-09 | `GET /admin` as A, with `PLANNER_ADMIN_USERS=bob` → 403 HTML containing `Admin access required`. |
| IT-USE-10 | `GET /admin` as B (an admin) → 200 HTML containing `Usage`, `Registered users`, the number, `Used the app 3 or more times`, and `As of Tue 10:00 Salt Lake City time.` (with clock T0). `Cache-Control: no-store`. |
| IT-USE-11 | Admin names are normalized: `PLANNER_ADMIN_USERS= Bob ,carol` makes `bob` and `carol` admins. `bobby` is not an admin. |
| IT-USE-12 | Usage data contains no session ids, search terms or paths (inspect the stored records). |

## 13. Notices (`IT-NOT`)

Configure one notice `{id:"n1", since:T0, title:"What's new", text:"Hello"}` unless stated otherwise.

| ID | Given / When / Then |
|---|---|
| IT-NOT-01 | A user created at T0+1 h: `GET /api/notices` → `[]` (`createdAt` is after `since`). |
| IT-NOT-02 | A user with `createdAt` = T0-1 day: `GET /api/notices` at T0+1 h → `[{"id":"n1","title":"What's new","text":"Hello"}]`. |
| IT-NOT-03 | A user with `createdAt` = T0+30 min (seeded directly in the store), but with a selection whose `createdAt` = T0-1 h: GET at T0+1 h → `[n1]`. |
| IT-NOT-04 | After `POST /api/notices/n1/seen` → 204, a GET → `[]`. Repeating the POST → 204. |
| IT-NOT-05 | Seen on one device means seen on all: two different session cookies for the same user id → after one POST, both see `[]`. |
| IT-NOT-06 | `until`: with `until = T0+2 h`, a returning user at T0+3 h → `[]`. |
| IT-NOT-07 | `POST /api/notices/unknown/seen` → 404. `POST /api/notices/BAD_ID!/seen` → 404. `POST` without Origin → 403. |
| IT-NOT-08 | Two notices n1 and n2, both eligible → returned in definition order. |
| IT-NOT-09 | With no `PLANNER_NOTICES` set, the reference notice `download-link` with the exact text of spec §4.6 is configured. |

## 14. Export (`IT-EXP`)

| ID | Given / When / Then |
|---|---|
| IT-EXP-01 | A: `POST /api/export` at T0 → 200 `{url, expiresAt}`. `url` starts with `ORIGIN/export/` and `expiresAt` = `2026-11-10T17:05:00.000Z`. |
| IT-EXP-02 | A has favorites `1302801` and `1233585` and interested `1239823`. `GET <url>` without a cookie at T0+1 min → 200. `Content-Disposition: attachment; filename="kubecon-na-2026-my-sessions-2026-11-10.json"`. The body is pretty-printed JSON with `counts = {favorite:2, interested:1}`, three `sessions` ordered by `session.startsAt`, each with `status`, `feed:"main"`, a `sourceUrl` equal to the main feed URL, `session.id` matching, raw `speakers` objects (with `fullName`), and `questionAnswers` entries with `question` text. `notFoundInFeeds = []`. |
| IT-EXP-03 | The body's `event`, `source`, `timeZone` and four `sources` equal the spec §6.13 and profile values. `generatedAt` = the download time. |
| IT-EXP-04 | The selections are read at download time: create the link, then add `1205589`, then download → it is included. |
| IT-EXP-05 | A selection for an id absent from every feed (seeded directly) → appears in `notFoundInFeeds`. |
| IT-EXP-06 | Expired: download at T0+301 s → 410 with the exact error JSON. |
| IT-EXP-07 | Using A's **session** token value as the export token → 410. A tampered token → 410. |
| IT-EXP-08 | `GET /export/not%20valid` and `GET /export/a/b` → 404 text `Not found`. `POST /export/<token>` → 404. |
| IT-EXP-09 | A feed failure during download → 502 `{"error":"Feed \"main\" failed: HTTP 500"}`. |
| IT-EXP-10 | Isolation: A's link exports only A's selections, even when B has others. |
| IT-EXP-11 | Nothing is written: after a download, `lastImportAt` and the stored sessions are unchanged. |
| IT-EXP-12 | `POST /api/export` without Origin → 403. |
| IT-EXP-13 | Priority: an id present in both main and sponsor is exported once, with `feed: "main"`. Golden case: any of the 14 sponsor ids, for example `1344383`, the first session in `testdata/feeds/sponsor.json`. |

## 15. Layout engine (`IT-LAY`)

| ID | Given / When / Then |
|---|---|
| IT-LAY-01 | **Golden:** `layoutDay` of the five favorites in `layout-reference.json` equals `expected`, with `conflictsWith` compared as sets. |
| IT-LAY-02 | Back-to-back: A 10:00–10:30 and B 10:30–11:00 → both `col 0`, `cols 1`, no conflicts. |
| IT-LAY-03 | Nested: A 10:00–12:00 and B 10:30–11:00 → A col 0, B col 1, both cols 2, conflicting with each other. |
| IT-LAY-04 | Chain: A 10:00–11:00, B 10:30–11:30, C 11:00–12:00 → one group. A col 0, B col 1, C col 0 (reuses the column), cols 2 for all. A conflicts with B; B conflicts with A and C; C conflicts with B. A and C do **not** conflict. |
| IT-LAY-05 | Cross-midnight `1340051` → start 1140, end 1440. `durationMinutes` = 300. `durationBarPercent` = 100. |
| IT-LAY-06 | Zero-length (start == end) → end = start, no conflicts, and `durationBarPercent` = 0. |
| IT-LAY-07 | End before start on the same day (bad data) → end clamped to start. |
| IT-LAY-08 | Tie-break: equal start → longer first; equal start and length → id ascending. |
| IT-LAY-09 | `durationBarPercent`: 31 min → 51.67 (±0.01); 30 → 50; 80 → 100. |
| IT-LAY-10 | An empty input gives an empty output. |

## 16. Client logic (`IT-CLI`)

These test the client's state and logic in isolation: a unit or component test in the client's own technology, with the API mocked. Rendering-level checks belong in `synthetic-e2e.md`.

| ID | Given / When / Then |
|---|---|
| IT-CLI-01 | Default day: browser clock `2026-11-11T06:30:00Z` (Tue 10 Nov 23:30 conference time) → `2026-11-10`. Clock `2026-11-11T07:30:00Z` → `2026-11-11`. Clock `2026-11-20T12:00:00Z` → `2026-11-08` (the first day). |
| IT-CLI-02 | Filter pipeline on the golden sessions, day Tue: no filters → 193. `allDays` → 857. Search `kubernetes` + allDays → 144. `ebpf` + allDays → 12. `zzzz-no-match` → 0. |
| IT-CLI-03 | Search is trimmed and case-insensitive and matches the title or speakerText only (not track or room): `"  OpenTelemetry "` + allDays → 25. |
| IT-CLI-04 | The track dropdown is ignored on track days: day Tue with the dropdown = `Security` → still 193. Day Mon with the dropdown = `Maintainer Summit` → 0 (no maintainer sessions on Monday; see `perDayPerTrack`). |
| IT-CLI-05 | The Tracks multi-filter applies only to track-day sessions: Tracks = {Security}, day Tue → 7. With allDays → 353 (Security on Tue 7 + Wed 7 + Thu 3, plus all 44 Sun and 292 Mon sessions). |
| IT-CLI-06 | Event filter: day Mon, event `FluxCon` → 12 sessions, all of whose events include `FluxCon`, and `1269558` is among them. |
| IT-CLI-07 | Count copy: 1 → `1 session`, 0 → `0 sessions`, 857 → `857 sessions`. |
| IT-CLI-08 | Render cap: allDays with no filters → 400 cards plus the overflow row. Count line `857 sessions`. |
| IT-CLI-09 | Mark state machine: the full table of spec §9.2 (6 transitions). Each produces the right request (method and body) and the right optimistic state. |
| IT-CLI-10 | Rollback: PUT returns 500 → the state reverts to the previous one and the toast is `Could not save. Check your connection and try again.` A network error behaves the same. A 401 shows the sign-in screen with no toast. |
| IT-CLI-11 | Badge: marks {`1302801`:favorite, `1233585`:favorite, `1239823`:interested, `0000`:favorite (unknown)} → `2★ 1✓`. Only interested → `1✓`. None → empty. |
| IT-CLI-12 | Tracks sheet list: on the golden data the order equals `tracksSheetOrder` (28 entries). With day = Tue, the counts equal `perDayPerTrack["2026-11-10"]`, with 0 for absent tracks (for example `Application Development + Delivery` → 0). |
| IT-CLI-13 | Track dropdown options equal `trackDropdownOptions` (31) and event options equal `eventDropdownOptions` (12), in code-unit order. A selected value that disappears after a reload resets to "all". |
| IT-CLI-14 | Tracks persistence: select {Security, Observability} → device storage holds both. A new client instance starts with them. Corrupt storage (`"{"`) → an empty filter, no crash. Storage that throws → the filter works in memory. |
| IT-CLI-15 | FAB label: 0 selected → `Tracks`; 2 → `Tracks (2)`. Visible only in Browse on track days. |
| IT-CLI-16 | Where-line: room `Salt Palace \| Level 1 \| Grand Ballroom H`, track `X`, no events → `Grand Ballroom H · X`. Events `[FluxCon, ArgoCon]` → `Grand Ballroom H · FluxCon, ArgoCon`. Empty room → `X`. |
| IT-CLI-17 | Time formatting comes from the strings only: `startsAt "2026-11-10T09:00:00"` shows `09:00` whatever the browser's time zone (test with the browser TZ set to `Asia/Tokyo` and to `UTC`). |
| IT-CLI-18 | `Last updated` formatting: `lastImportAt "2026-11-28T03:26:00Z"` → `Last updated Fri 20:26` (conference time zone). |
| IT-CLI-19 | Export expiry formatting: `expiresAt "2026-11-10T17:05:00.000Z"` → `Valid for 5 minutes, until 10:05 Salt Lake City time.` |
| IT-CLI-20 | Detail race: open A (slow response), then open B (fast). A's late response does not replace B's content. |
| IT-CLI-21 | Ping throttle: with a mocked clock, events at 0 s, 10 s and 59 s → no ping (page load counts as the last ping). At 61 s → one ping. At 62 s → none. |
| IT-CLI-22 | Notices: two unseen notices → one box with the first title and two paragraphs. Two `seen` POSTs are sent in order before any user interaction. A failure of GET notices → no box and no error shown. |
| IT-CLI-23 | Grid geometry: for the reference favorites, the grid spans 08:00–18:00 (`lo=480`, `hi=1080`) with 11 hour lines. Block `1302801` has `top = (540-480)*1.3 = 78` px and `height = 31*1.3-2 = 38.3` px, so it is **short**. Block `1250326` has `height = 80*1.3-2 = 102` px, `left = 0%` and `width = 33.33%`. |
| IT-CLI-24 | Grid range extension: a favorite at 07:15–07:45 → `lo = 420` (07:00). A favorite until 19:10 → `hi = 1200` (20:00). |
| IT-CLI-25 | HTML safety: a session titled `<img src=x onerror=alert(1)>` renders as literal text in the card, the grid block and the detail sheet. A description with `<b>` shows the tag characters literally. |
| IT-CLI-26 | Link safety: a detail response with `slidesUrl: "javascript:alert(1)"` renders no Slides link. |

## 17. Cross-component integration (`IT-INT`)

| ID | Given / When / Then |
|---|---|
| IT-INT-01 | **Re-import keeps marks:** A marks `1302801` (favorite) and `1239823` (interested). FEED-SERVER then removes `1302801`, and `POST /api/import` → `removed:1`. `GET /api/selections` still lists both. `GET /api/sessions` has no `1302801`. FEED-SERVER restores it and imports again → `added:1`, and the mark is effective again. |
| IT-INT-02 | **Marks need an existing session:** after `1302801` is removed (IT-INT-01), `PUT /api/selections/1302801` → 404 `unknown session`, while `DELETE` → 204. |
| IT-INT-03 | **Export after removal:** in the removed state, A's export includes `1302801` in `notFoundInFeeds` (FEED-SERVER no longer serves it). |
| IT-INT-04 | **Register → use → usage:** A registers through SIGNIN at T0, loads the app's API calls (`/api/me`, `/api/sessions`, `/api/selections`, `/api/notices`) at T0, then pings at T0+20 min → `stats()` = `{registered:1, engaged:0}` and visits = 2. |
| IT-INT-05 | **Notice for a returning user across the sign-in flow:** the store has user `alice` with `createdAt` T0-2 d. Notice `since = T0-1 d`. `POST /auth/signin` as `alice` → `GET /api/notices` → `[download-link]` → POST seen → GET → `[]`. |
| IT-INT-06 | **Token secret rotation:** after deleting the key and restarting (a new key is generated), A's old cookie → 401 and an old export link → 410. A's selections are intact after signing in again. |

## 18. Token signing key lifecycle (`IT-KEY`)

Use the implementation's secret-store adapter, pointed at a throwaway store (a temporary directory for the file-based local store, or a test namespace of the platform store).

| ID | Given / When / Then |
|---|---|
| IT-KEY-01 | Given an empty secret store, when the app starts, then `PLANNER_TOKEN_SECRET` exists in the store, is at least 32 bytes, the app serves requests, and the log contains `token signing key generated` but not the key. |
| IT-KEY-02 | Given the store from IT-KEY-01 and a session cookie issued by the first run, when the app restarts, then the key is unchanged (byte-for-byte) and the cookie is still accepted. |
| IT-KEY-03 | Two empty stores give two different keys (the key is random). |
| IT-KEY-04 | Given a key of 10 bytes in the store, the app refuses to start, with an error naming `PLANNER_TOKEN_SECRET`, and the stored value is left unchanged. |
| IT-KEY-05 | Race: given an empty store, start 5 instances (or run 5 concurrent create-if-absent calls). Then the store holds one key, and a cookie issued by any instance is accepted by every other instance. |
| IT-KEY-06 | For the file-based local store, the key file is created with permissions readable only by its owner (`0600` or the platform equivalent), outside the repository directory. |
| IT-KEY-07 | Given an operator-set key of 48 bytes, the app uses it unchanged and does not log `generated`. |
| IT-KEY-08 | The key value appears in no HTTP response, no log line and no file in the repository (grep the captured output and the working tree for it). |
| IT-INT-07 | **Scheduled refresh vs. API:** a scheduled refresh that adds a session makes it appear in the next `GET /api/sessions`, and `lastImportAt` reflects the refresh time. |
| IT-INT-08 | **Logout and the export link:** an export link created before sign-out still works until it expires (the token is the credential). |
