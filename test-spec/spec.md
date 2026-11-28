# Conference Planner — Behavioural Specification

Version 1.0 · 2026-11-27

This document specifies a web application that lets conference attendees browse a conference schedule, mark the sessions they care about, and see their personal day plan. It is written so that the application can be built from scratch on **any** technology stack (any language, any web framework, any hosting platform, any database) and still behave identically.

The companion documents are:

| Document | Purpose | Given to the builder? |
|---|---|---|
| `spec.md` (this file) | Intent, domain, components, contracts, errors, algorithms, security, configuration, process | Yes |
| `ui-spec.md` | Screens, visual language, copy, interactions, accessibility and test hooks, reference screenshots | Yes |
| `integration-tests.md` | Component and integration test catalogue (to be written first, red → green) | Yes |
| `synthetic-e2e.md` | End-to-end scenarios the builder runs against the whole system with fakes | Yes |
| `holdout-e2e.md` | Acceptance scenarios run by a separate evaluator against a real deployment | **No** (evaluator only) |
| `testdata/` | Frozen real schedule feeds and golden expected outputs | Yes |
| `screenshots/` | Reference screenshots of the original application | Yes |

---

## 0. Conventions

- **MUST / MUST NOT / SHOULD / MAY** are used in the RFC 2119 sense.
- `code` font marks literal strings: field names, paths, user-visible copy. User-visible copy in this spec and in `ui-spec.md` is **normative**; tests compare it exactly (including typographic characters such as `–`, `…`, `★`, `✓`, `☆`).
- "Conference time" means the conference's local wall-clock time zone (`America/Denver` for the reference conference).
- "The store" is whatever persistence the implementation chooses (relational DB, document DB, files, memory for tests). Nothing in this spec requires SQL.
- Section numbers (for example §6.5) are stable and are referenced by the test documents.
- Intent paragraphs are marked **Intent:**. They explain *why*; when a detail is ambiguous, choose the reading that best serves the stated intent.

---

## 1. Product intent

### 1.1 The problem

A large conference (here: KubeCon + CloudNativeCon North America 2026, Salt Lake City, 8–12 November 2026) publishes its schedule as several separate feeds: the main conference, the co-located events, the maintainer summit and sponsor sessions. The official site is slow on a phone, splits the program across sites, and has no single place to say "I'm going to this" versus "I want to watch this later".

### 1.2 Who uses it and how

- **Attendees**, mostly on a **phone**, often one-handed, walking between rooms, on congested conference Wi-Fi.
- They open the app many times a day for a few seconds: "what is on now / next?", "where is it?", "what did I plan?".
- Before the conference and in the evenings they browse more deeply and plan.
- After the conference they come back for slides and recordings of what they marked.
- An **operator** (the person who runs the deployment) wants to know whether anyone is actually using it.

### 1.3 Goals

1. One merged, de-duplicated schedule from all feeds, shown in local conference time.
2. Instant browsing: day tabs, free-text search, track and co-located-event filters with **no server round-trip per keystroke**.
3. Two mutually exclusive personal marks per session:
   - **Favorite (★)**: "I plan to attend". These sessions make up *My schedule*.
   - **Interested (✓)**: "I want to watch the recording or read the slides later".
4. *My schedule*: a per-day time grid of favorites that makes **conflicts** (overlaps) obvious.
5. Marks are stored on the server under a **username**, so they follow the user across devices. Signing in is just typing the username: no password and no identity provider (§6.8).
6. A shareable short-lived **download link** with full raw details of the user's marked sessions, for use in other tools.
7. The schedule can be refreshed on demand and on a timer, without ever losing anyone's marks.
8. Minimal, privacy-respecting usage statistics for the operator.
9. A one-time "What's new" notice to tell returning users about a new feature.

### 1.4 Non-goals

- No editing of the schedule. The feeds are the only source of truth.
- No social features, no sharing of marks between users, no comments or ratings.
- No real authentication: no passwords, no OAuth, no identity verification. This is deliberate. The spec exists to compare AI-driven ways of building software, and removing authentication makes building and testing much simpler (§6.8, §11.1).
- No email, push notifications or calendar sync. The original application had email summaries and inbound mail handling; they are deliberately **out of scope**.
- No offline-first sync engine. Graceful failure with clear messages is enough.
- No time-zone conversion for the viewer. Everyone sees conference local time.

### 1.5 Design principles

- **The phone is the primary device.** Tap targets are at least 44×44 CSS px, layout is single-column, and dialogs are bottom sheets.
- **The server holds personal state; the client holds view state.** Marks live on the server. Filters, the selected day, the scroll position and the Tracks selection live in the client. The Tracks selection persists on the device only.
- **Wall-clock times are text, not instants.** Feed times are local wall-clock strings. They MUST NOT be passed through time-zone conversion for display, grouping or layout (see §4.1).
- **Third-party content is untrusted.** Everything that comes from a feed is escaped when rendered. Only absolute `https:` URLs from feeds are ever turned into links.
- **Nothing optional may break the core.** Usage tracking, notices and similar features MUST NOT cause a core request (schedule, marks) to fail.
- **Fail closed on sessions, fail soft on content.** A bad or expired session token, or one naming a user that no longer exists, means "not signed in". A failed feed means "keep the schedule you have".

---

## 2. Glossary

| Term | Meaning |
|---|---|
| Feed | One public schedule document published by the schedule provider (Sessionize) for one part of the conference. There are four feed *kinds*: `main`, `colocated`, `maintainer`, `sponsor`. |
| Session | One schedulable item: a talk, a break, registration, a keynote and so on. Identified by the feed's session `id` (a string of digits). |
| Track | The single category a session is filed under (for example `Security`, `Keynote Sessions`, `🚨 Contribfest`). |
| Co-located event | A named one-day event within the conference week (for example `FluxCon`). A session lists zero or more events. |
| Track day | A day on which the main conference tracks run (Tue 10 – Thu 12). The multi-select Tracks filter applies only to sessions on track days. |
| Mark / Selection | The user's status for a session: none, `favorite` or `interested`. |
| Import | Fetch all feeds, parse, merge, and store the result, replacing the previous schedule. |
| Username | The name a person types to sign in. Normalized (trimmed, lowercased) it is the **user id**. |
| User id | The normalized username. |
| Token | A signed, typed, expiring string issued by the server (session cookie, export link). |
| Returning user | A user who used the app before a notice's `since` instant. |
| Visit | A burst of activity separated from the previous activity by more than 15 minutes. |

---

## 3. Conference profile (reference configuration)

All conference-specific constants live in one **conference profile**. The implementation MUST read them from configuration or data and MUST NOT scatter them through the code. The tests use exactly this profile.

| Key | Reference value |
|---|---|
| `name` | `KubeCon + CloudNativeCon North America 2026` |
| `shortName` (brand) | `KubeCon NA 2026 planner` |
| `headline` (sign-in heading) | `KubeCon + CloudNativeCon NA 2026` |
| `tagline` | `Salt Lake City, 8 to 12 November.` |
| `timeZone` | `America/Denver` |
| `timeZoneLabel` (footer) | `Times: Salt Lake City (MST)` |
| `cityLabel` (used in copy) | `Salt Lake City` |
| `days` (ordered) | `2026-11-08` `Sun 8`, `2026-11-09` `Mon 9`, `2026-11-10` `Tue 10`, `2026-11-11` `Wed 11`, `2026-11-12` `Thu 12` |
| `trackDays` | `2026-11-10`, `2026-11-11`, `2026-11-12` |
| `feeds` (priority order) | `main` → `svi82w6c`, `colocated` → `ayajbd6b`, `maintainer` → `qtujim6y`, `sponsor` → `etvmcsmr` |
| `feedBaseUrl` | `https://sessionize.com/api/v2` (feed URL = `<feedBaseUrl>/<code>/view/All`) |
| `exportFilePrefix` | `kubecon-na-2026-my-sessions-` |
| `exportTimeZoneNote` | `Session times are local Salt Lake City wall-clock time (America/Denver, MST = UTC-7)` |

Fixed application constants (not expected to vary):

| Constant | Value | Used in |
|---|---|---|
| Feed fetch timeout | 20 s per feed | §6.2 |
| Session token lifetime | 7 days | §6.8 |
| Username length | 2–32 characters after normalization | §6.8 |
| Export link lifetime | 5 minutes | §6.13 |
| Usage write throttle | 60 s | §6.11 |
| Visit gap | 15 minutes | §6.11 |
| Engaged threshold | ≥ 3 visits | §6.11 |
| Client activity ping throttle | 60 s | §6.16 |
| Browse list render cap | 400 cards | ui-spec |
| Toast duration | 3 s | ui-spec |
| Grid scale | 1.3 px per minute | §9.6 |
| Grid default range | 08:00–18:00 | §9.6 |

---

## 4. Domain model

### 4.1 Time representation

- Feed times are local wall-clock strings: `YYYY-MM-DDTHH:MM` or `YYYY-MM-DDTHH:MM:SS`, with no offset. They are stored and returned **verbatim**.
- `day` = the first 10 characters of `startsAt`.
- Displayed times `HH:MM` = characters 11–16 of the string. They are **never** computed through a Date or time-zone library.
- Minutes since local midnight = `HH*60 + MM`.
- A session whose `endsAt` date is later than its `startsAt` date is treated as ending at **24:00 (1440)** of its start day, both for layout and for duration.
- Instants such as `lastImportAt`, `expiresAt` and `generatedAt` are ISO-8601 UTC strings (for example `2026-11-28T03:26:00.000Z`). When shown to the user they are formatted in the conference time zone.

### 4.2 Session (normalized)

The importer (§6.3–6.5) produces this record. `testdata/expected/sessions.normalized.json` holds all 857 reference records in this exact shape and order.

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Feed session id |
| `source` | `"main" \| "colocated" \| "maintainer" \| "sponsor"` | Feed kind the record came from (after de-duplication) |
| `title` | string | Trimmed title |
| `description` | string | Description verbatim, or `""` |
| `day` | string `YYYY-MM-DD` | See §4.1 |
| `startsAt`, `endsAt` | string | Verbatim wall-clock strings |
| `room` | string | Room name, or `""` |
| `track` | string | See §6.3 |
| `format` | string or `null` | See §6.3 |
| `events` | string[] | Co-located event names |
| `speakers` | `{name, company, title}[]` | Resolved speakers in feed order |
| `speakerText` | string | `"Name (Company), Name"`: used for display and search |
| `slidesUrl` | string | https slides link, or `""` |
| `recordingUrl` | string | https recording link, or `""` |
| `links` | object | All https links, keyed in the fixed order `Slides`, `Recording`, `Live stream`, `GitHub`, `Demo`, `Website`; absent keys omitted |

**Session summary** (the list view) = `id, source, title, day, startsAt, endsAt, room, track, format, events, speakerText, hasSlides`, where `hasSlides = slidesUrl !== ""`.

### 4.3 Selection

`(userId, sessionId) → { status: "favorite" | "interested", createdAt: instant }`. At most one per pair. `createdAt` is set on first insert and is **not** changed when the status changes. Selections reference sessions by id **without** referential integrity: a selection survives a re-import that removes its session.

### 4.4 User

A user is created explicitly when someone chooses to create a username (§6.8):

`userId → { createdAt: ms, lastSeen: ms, visits: int }`

`createdAt` also serves as "first seen". There is also an append-only activity log `(userId, at: ms)`. Only who and when are recorded, never what the user did. Users are never deleted by the application.

### 4.5 Import metadata

`lastImportAt` (instant) and `lastImportResult` (`{added, updated, removed, total}`).

### 4.6 Notice

Static definitions `{ id, since: instant, until?: instant, title, text }` plus a per-user record of the notices that user has seen (`(userId, noticeId) → seenAt`).

Reference notice set (configurable; the tests override `since` and `until`):

```
id:    download-link
since: 2026-11-12T23:50:00Z
title: What's new
text:  You can now download your ★ favorite and ✓ interested sessions, with full Sessionize details. Tap the share icon at the top to get a download link.
```

### 4.7 Identity

`{ userId: "<normalized username>" }`. The username is also what the header displays. There is no email and no provider.

---

## 5. Architecture (logical)

The implementation is free to merge or split modules, but each **component** below MUST exist as an identifiable unit with the stated contract, so it can be tested in isolation. The diagram shows logical dependencies, not deployment.

```
            ┌────────────────────── Web client (§6.16) ──────────────────────┐
            │ App state · Browse · My schedule · Sheets · Toast · Ping       │
            │ uses: Layout engine (§6.14, pure, shared)                      │
            └───────────────▲───────────────────────────────────────────────┘
                            │ HTTP JSON (§7)
┌───────────────────────────┴──────────── HTTP layer (§6.15) ─────────────────────────────┐
│ Router · Security headers · Request guard (auth → origin check → usage touch) · Errors  │
└──┬──────────┬────────────┬────────────┬────────────┬─────────────┬────────────┬─────────┘
   │          │            │            │            │             │            │
 Users &    Selections  Importer     Export       Notices       Usage/Admin  Scheduled
   │        (§6.10)     (§6.5)       (§6.13)      (§6.12)       (§6.11)      refresh (§6.6)
   │          │          │  │          │  │                        │            │
 sign-in    Store     Parser Merger  Token svc                     Store       Importer
 (§6.8)     (§6.5)    (§6.3)(§6.4)   Feed source
   │                     │            (§6.2)
 Token svc (§6.7)      Feed source (§6.2)
 Store

Ports (replaceable in tests): Clock (§6.1) · Feed source (§6.2) · Store · Random
```

**Ports** are the seams that tests replace:

| Port | Production | Test double |
|---|---|---|
| Clock | System time | Fixed or steppable clock |
| Feed source | HTTPS to `feedBaseUrl` | Static HTTP server serving `testdata/feeds/*.json` at the same paths, or an in-process fake |
| Store | Any database | In-memory or throwaway instance of the real store |
| Random | Cryptographic RNG | Seeded or deterministic source, for token tests only |

---

## 6. Components and interface contracts

Each component lists its **intent**, its **interface** (written as language-neutral pseudo-signatures), its **rules**, and its **errors**. Errors are named types; how they map to HTTP is defined in §8.

### 6.1 Clock

**Intent:** make every time-dependent rule testable. The original application's tests broke once real time moved past its hard-coded dates. That MUST NOT be possible here.

```
now() -> instant            // ms precision
```

- Every component that reads the time (tokens, usage, notices, import metadata, export, admin "as of", the client's default day) MUST obtain it from the Clock.
- The server Clock MAY be overridden by configuration `PLANNER_TEST_NOW` (ISO instant, §12). The override MUST be ignored unless `PLANNER_ENABLE_TEST_HOOKS=true`.
- The client's "today" comes from the browser clock. Tests control it with the browser automation tool's clock API.

### 6.2 Feed source

**Intent:** a single seam for all outbound schedule traffic, so that tests and evaluators can point the whole application at frozen data simply by changing a base URL.

```
fetchFeed(kind) -> RawFeedJson            // throws FeedError
fetchAllFeeds() -> map kind -> RawFeedJson // all four in parallel; all-or-nothing
feedUrl(kind) -> string                    // "<feedBaseUrl>/<code>/view/All"
```

Rules:
- Requests send `Accept: application/json` and have a **20 s** timeout per feed.
- All four feeds are requested concurrently. If **any** fails, the whole call fails with the first failing feed's error, and **nothing** is written anywhere.

Errors (`FeedError`, whose message is user-visible, §8):

| Condition | Message |
|---|---|
| Non-2xx status | `Feed "<kind>" failed: HTTP <status>` |
| Network error or timeout | `Feed "<kind>" failed: <reason>` (the reason is implementation text, for example `The operation was aborted due to timeout`) |
| Body is not JSON | `Feed "<kind>" failed: <parse reason>` |

### 6.3 Feed parser (pure)

**Intent:** turn one feed's provider-specific JSON into normalized sessions, applying the per-feed conventions the conference uses to encode tracks, events and links.

```
parseFeed(kind, rawJson) -> Session[]     // throws FeedShapeError
httpsUrl(value) -> string                 // "" unless an absolute https URL
stripLead(text) -> string                 // drop leading chars that are not letters or digits
```

Raw feed shape (see `testdata/feeds/*.json`): an object with arrays `sessions`, `speakers`, `questions`, `categories`, `rooms`.

Rules, in order:

1. **Shape check.** If the input is not an object, or any of the five arrays is missing or not an array, throw `FeedShapeError("Feed \"<kind>\": unexpected JSON shape")`.
2. **Rooms:** `room.id → room.name` (ids compared as strings).
3. **Questions:** `trim(question.question) → question.id`. The questions of interest are `Company`, `Speaker Title`, `Presentation Slides`, `GitHub Repository`, `Project Demo`, `Website`. Any of them may be absent from a given feed.
4. **Speakers:** for each speaker:
   - `answers` = that speaker's `questionAnswers` whose `answerValue` is non-null and non-blank after trimming. Values are trimmed.
   - `name` = `fullName` if present, otherwise `"<firstName> <lastName>"`, then trimmed.
   - `company` = answer to `Company`, otherwise `""`.
   - `title` = if `company` is non-empty, the answer to `Speaker Title` (or `""`). Otherwise the trimmed `tagLine` if non-empty, else the answer to `Speaker Title`, else `""`.
5. **Category items:** `item.id → { category: trim(category.title), name: item.name }`.
6. **Sessions:** for each raw session:
   - Skip it unless both `startsAt` and `endsAt` match `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(:\d{2})?$`.
   - `cats` = the resolved category items of `categoryItems` (unknown ids ignored). `inCat(title)` = names of the items in `cats` whose category equals `title`.
   - **Track, events and format by feed kind:**
     - `colocated`: `all = inCat("All Sessions").map(stripLead)`. `special` = the first name in `all` that is one of `Breaks`, `Experiences`, `Registration`. `track = special ?? "CNCF-hosted Co-located Events"`. `events` = the names in `all` that are not special. `format = stripLead(first of inCat("Session format"))`, or `null`.
     - `maintainer`: `track = "Maintainer Summit"`, `events = ["CNCF Maintainer Summit"]`, `format = first of inCat("Session Category")`, or `null`.
     - `main` and `sponsor`: `track = first of inCat("All Sessions")` (**not** stripped), or `"Other"`; `events = []`; `format = null`.
   - `speakers` = the `speakers` ids resolved through step 4, in order, dropping unknown ids.
   - `speakerText` = the speakers joined with `", "`, each written as `Name (Company)` when the company is non-empty, otherwise `Name`.
   - `title` = trimmed title. `description` = `description` as a string, or `""` if null or absent.
   - `room` = the room name for `roomId`, or `""` if `roomId` is null or unknown.
   - `slidesUrl` = `httpsUrl(answer to "Presentation Slides")`. `recordingUrl` = `httpsUrl(recordingUrl)`.
   - `links`: from the session's `questionAnswers`, `Presentation Slides`→`Slides`, `GitHub Repository`→`GitHub`, `Project Demo`→`Demo`, `Website`→`Website`; plus `recordingUrl`→`Recording` and `liveUrl`→`Live stream`. Each passes through `httpsUrl`, and empty values are omitted. Keys are emitted in the fixed order `Slides, Recording, Live stream, GitHub, Demo, Website`.
7. `httpsUrl(v)`: if `v` is a string, trim it. If the result parses as an absolute URL whose scheme is `https:`, return the trimmed string; otherwise return `""`.
8. `stripLead(s)`: remove the longest prefix of characters that are neither Unicode letters nor Unicode digits (`"☕ Breaks"` → `"Breaks"`).

Golden values (from the reference data): every feed parses with 0 sessions skipped. Parsed counts are main 603, colocated 229, maintainer 40, sponsor 14.

### 6.4 Feed merger (pure)

**Intent:** present each real-world session exactly once. The feeds overlap: sponsor sessions also appear in the main feed, the main feed has umbrella placeholder entries for whole co-located events, and both main and co-located feeds list registration desks.

```
mergeFeeds(map kind -> Session[]) -> Session[]   // input map may be in any order
```

Steps (in this order):
1. **De-duplicate by id.** Walk the feeds in priority order `main, colocated, maintainer, sponsor` and keep the first occurrence of each id.
2. **Drop umbrella placeholders:** if the `colocated` input is non-empty, remove every session whose `source != "colocated"` and whose `track == "CNCF-hosted Co-located Events"`.
3. **Drop duplicate registration:** if the `main` input contains any session with `track == "Registration"`, remove every session with `source == "colocated"` and `track == "Registration"`.
4. **Order** by `startsAt` (plain string comparison), then by `id` left-padded with `"0"` to 12 characters (string comparison).

Golden values: 886 parsed → 872 after step 1 (14 repeated ids, all of them sponsor sessions that also appear in main) → 861 after step 2 (11 umbrella placeholders) → **857** after step 3 (4 co-located registration entries). Per source: main 592, colocated 225, maintainer 40, sponsor 0.

### 6.5 Schedule store and importer

**Intent:** replace the stored schedule with the merged result in one pass, report what changed, and **never** touch user data.

```
runImport() -> ImportResult { added, updated, removed, total }   // throws FeedError | FeedShapeError | EmptyImportError | StoreError
storeSessions(sessions, now) -> ImportResult
listSessions() -> SessionSummary[]        // ordered by startsAt, then id (plain string order)
getSession(id) -> Session | null
lastImportAt() -> instant | null
```

Rules:
- `runImport` = Feed source `fetchAllFeeds` → `parseFeed` for each → `mergeFeeds` → `storeSessions`.
- `storeSessions`:
  - If `sessions` is empty, throw `EmptyImportError("Import produced 0 sessions; keeping the stored schedule")` and change nothing.
  - Compare each incoming session with the stored record of the same id, **field by field over all fields of §4.2**. Absent → `added`. Different → `updated`. Identical → untouched (no write needed).
  - Stored ids not in the incoming set are deleted and counted as `removed`.
  - `total` = the incoming count.
  - Set `lastImportAt = now` and `lastImportResult = {added, updated, removed, total}`, even when nothing changed.
  - SHOULD be atomic. If the store cannot be atomic, a failure part-way MUST leave every session either in its old state or in its new state, never corrupt. The next successful import restores consistency.
- Selections, users, activity and notices-seen are **never** modified by an import.
- On the reference data, importing into an empty store gives `{added: 857, updated: 0, removed: 0, total: 857}`. Importing the same data again gives `{0, 0, 0, 857}`.

### 6.6 Scheduled refresh

**Intent:** keep the schedule (and especially newly published slide links) fresh without anyone pressing the button.

```
scheduledRefresh(at: instant) -> outcome string
```

- Runs `runImport` once per day at a configurable time (`PLANNER_REFRESH_CRON`, default 06:00 UTC = midnight Central). It may be disabled (`off`).
- Optional window `PLANNER_REFRESH_FROM` / `PLANNER_REFRESH_UNTIL` (dates). Outside the window, return `skipped` without fetching.
- On failure, log the error and keep the stored schedule. It MUST NOT throw out of the scheduler.
- The scheduling mechanism (cron, timer, platform scheduler) is the implementation's choice. The function MUST be invokable directly in tests.

### 6.7 Token service

**Intent:** one mechanism for all bearer artifacts the server hands out, with no possibility of using one kind where another is expected.

```
sign(type, claims, ttlSeconds) -> token string
verify(type, token) -> claims | null
```

- A token carries at least `typ` and `exp` (seconds since epoch) plus claims. It is integrity-protected with the server's token signing key (`PLANNER_TOKEN_SECRET`, generated and stored automatically, §12.3), for example `base64url(json) "." base64url(HMAC-SHA256)`. Any scheme with equivalent integrity is allowed.
- Token alphabet: URL-safe characters only (`[A-Za-z0-9_.-]`), because tokens appear in URL paths.
- `verify` returns `null` (never throws) when:
  - the token is missing, malformed, has the wrong number of parts or fails base64 decoding;
  - the signature does not match, or the secret is empty;
  - `exp` is missing, non-numeric, or `exp*1000 < now`;
  - `typ` differs from the expected type.
- Signature comparison MUST be constant-time.
- Types: `session` (claims: `uid`) and `export` (claims: `uid`).
- Both types MUST carry a non-empty string `uid` that is a valid normalized username (§6.8.1).

### 6.8 Users and sign-in (username only, no authentication)

**Intent:** people sign in by typing a username, with no password and no identity provider. The username keeps a person's marks together across devices. A typo must not silently create a second, empty account, so an unknown username is never created without an explicit confirmation. **This is not authentication.** Anyone who types someone else's username becomes that user. That is accepted on purpose: the application is a test bed for comparing ways of building software, and leaving out real authentication keeps building and testing simple (§11.1).

#### 6.8.1 Usernames

```
normalize(input) -> string        // trim surrounding whitespace, then lowercase (ASCII)
isValid(normalized) -> bool       // ^[a-z0-9][a-z0-9._-]{1,31}$  (2–32 chars)
```

- Users are identified by the **normalized** username. `Alice`, ` alice ` and `ALICE` are the same user, `alice`.
- Invalid input (empty, too short, too long, or containing other characters, including inner spaces and non-ASCII letters) is rejected with `ValidationError("Use 2–32 letters, digits, dots, dashes or underscores, starting with a letter or digit.")`.

#### 6.8.2 Interface

```
POST /auth/signin    {"username": "<text>"}     // sign in to an existing user, or report that it is unknown
POST /auth/register  {"username": "<text>"}     // create the user (after confirmation) and sign in
GET|POST /auth/logout                           // clear the session cookie, 302 to "/"
currentUser(request) -> Identity | null
userExists(userId) -> bool
createUser(userId, now) -> "created" | "existed"
```

Both POST routes are JSON endpoints. Like state-changing API routes, they require `Origin` to equal the app origin (403 `{"error":"forbidden"}` otherwise) and are subject to the body-size limit (413).

#### 6.8.3 `POST /auth/signin`

Checks run in this order:

| # | Condition | Response |
|---|---|---|
| 1 | Bad Origin | 403 `{"error":"forbidden"}` |
| 2 | Body too large | 413 `{"error":"request body too large"}` |
| 3 | Body is not JSON | 400 `{"error":"invalid JSON body"}` |
| 4 | `username` missing, not a string, or invalid after normalization | 400 `{"error":"Use 2–32 letters, digits, dots, dashes or underscores, starting with a letter or digit."}` |
| 5 | No user with that id | 200 `{"status":"unknown","username":"<normalized>"}`. **No cookie** is set and nothing is written. |
| 6 | The user exists | 200 `{"status":"signed-in","userId":"<normalized>"}` + session cookie. The sign-in counts as activity (usage touch, §6.11). |

#### 6.8.4 `POST /auth/register`

Checks 1–4 are the same as for sign-in. Then:
- **The user does not exist:** create it (`createdAt = lastSeen = now`, `visits = 1`, plus one activity row) and return **201** `{"status":"created","userId":"<normalized>"}` + session cookie.
- **The user already exists** (for example, someone else created it between the check and the confirmation): don't change it; return **200** `{"status":"signed-in","userId":"<normalized>"}` + session cookie, and count it as activity. Registration is therefore idempotent.
- Creation MUST be race-safe. Two concurrent registrations of the same name produce exactly one user: one gets 201 and the other gets 200.

#### 6.8.5 Session cookie

- The value is `sign("session", {uid}, 7 days)`.
- Attributes: HttpOnly, Secure (§6.8.7), SameSite=Lax, Path=`/`, Max-Age=604800.
- Responses that set it carry `Cache-Control: no-store`.

#### 6.8.6 Current user and logout

- `currentUser(req)` = `verify("session", cookie)`, **and** the user record must still exist. Otherwise it returns `null`. (After a store reset, everybody is signed out.)
- Logout: clear the session cookie (Max-Age=0) and 302 to `/`. GET and POST are both accepted, without an Origin check (logging someone out is harmless).
- Any other `/auth/*` path or method → 404 `Not found`.

#### 6.8.7 Local development cookies

The `Secure` attribute MAY be omitted only when the origin is `http://localhost` or `http://127.0.0.1`.

#### 6.8.8 Post-sign-in destination

The sign-in screen accepts `?next=/admin`. After a successful sign-in or registration, the client navigates to `/admin` if `next` was exactly `/admin`; otherwise it stays on the planner. Any other `next` value is ignored (no open redirect).

### 6.9 Request guard (API)

**Intent:** a single, ordered gate in front of every `/api/*` route.

For every request whose path starts with `/api/`:
1. `user = currentUser(req)`. If null → `401 {"error":"unauthorized"}`.
2. If the method is not GET or HEAD and the `Origin` header is not exactly the app's origin → `403 {"error":"forbidden"}`. A missing `Origin` counts as a mismatch.
3. Usage touch (§6.11). **Any failure is logged and swallowed.**
4. Route. Unknown route or method → `404 {"error":"not found"}`.

Because of the ordering, an unauthenticated cross-origin POST gets 401, not 403. An authenticated cross-origin request is rejected before any state change or usage write.

### 6.10 Selections service

**Intent:** store each user's marks with exactly one status per session. Changing a mark is a single idempotent call.

```
list(userId) -> [{id, status}]                // ordered by createdAt ascending
set(userId, sessionId, status) -> void         // upsert; throws UnknownSession
clear(userId, sessionId) -> void               // idempotent
```

- `set` requires the session id to exist in the **current** stored schedule; otherwise `UnknownSession`.
- `set` on an existing pair changes `status` and keeps `createdAt`.
- `clear` succeeds whether or not the pair or the session exists.
- A user's operations never read or affect another user's rows (§11 isolation).
- Selections whose session no longer exists are kept. Clients ignore them in counts and views, and the export reports them in `notFoundInFeeds`.

### 6.11 Usage tracker and admin statistics

**Intent:** answer "how many people signed in, and how many came back?" with minimal data and bounded write volume.

```
touch(userId, nowMs) -> void
stats() -> { registered, engaged }
```

`touch` rules:
- The user record always exists (it is created at registration, §6.8.4).
- **`now - lastSeen < 60 000`:** no change at all.
- **Otherwise:** `visits += 1` if `now - lastSeen > 900 000` (15 min), else `+0`. Then `lastSeen = now`.
- **Activity log:** append `(userId, now)` unless an entry for this user exists with `at > now - 60 000`.
- The record update and the log append SHOULD be done together. Failure of either MUST NOT fail the surrounding request (§6.9).

`stats`: `registered` = number of users (every created username); `engaged` = number with `visits ≥ 3`.

Admin page access (`GET /admin`):
- Not signed in → 200 HTML page `Sign in required` with the text `Sign in to see usage statistics.` and a primary button `Sign in` linking to `/?next=/admin`.
- Signed in but not an admin → 403 HTML page titled `Admin access required` with the text `The usage page is only available to the planner's administrators.` and a `Back to the planner` link to `/`.
- Admin = the signed-in user id appears in `PLANNER_ADMIN_USERS` (a comma-separated list of usernames, normalized before comparison).
- Admin → 200 HTML page (see ui-spec §U12). It is computed at request time with `Cache-Control: no-store`.

### 6.12 Notices ("What's new")

**Intent:** tell people who were already using the app before a feature shipped about that feature, exactly once, on whichever device they open next, and never bother brand-new users who are seeing it all fresh anyway.

```
unseen(userId, now) -> [{id, title, text}]     // in definition order
markSeen(userId, noticeId) -> bool             // false if the id is unknown
```

- A notice is **shown** to a user when all of these hold:
  1. `until` is absent or `now < until`;
  2. the user has no seen record for it;
  3. the user is **returning**: the user's `createdAt < since`, **or** the user has any selection with `createdAt < since`.
- `markSeen` on a known id records `(userId, id, now)` idempotently (a repeat keeps the first `seenAt`) and returns true. On an unknown id it returns false and writes nothing.
- Notice definitions come from configuration (`PLANNER_NOTICES`, a JSON array). If it is absent, the reference set of §4.6 applies.
- A username created after `since` never sees the notice (it is new, so everything is new to it).

### 6.13 Export (download link)

**Intent:** let a user hand all raw details of their marked sessions to another tool (a notebook, an LLM, a spreadsheet) through a link that works without signing in, but only for a few minutes. The data is fetched fresh, so new slide links are included.

```
createLink(userId, origin, now) -> { url, expiresAt }
download(token) -> HTTP response
```

`createLink`:
- `exp = floor(now/1000) + 300`.
- `url = <origin>/export/<sign("export", {uid}, 300s)>`.
- `expiresAt = ISO(exp*1000)`.

`download(token)`, served at `GET /export/{token}`. It needs **no** session cookie; the token is the credential.

| Case | Response |
|---|---|
| Path segment not matching `[A-Za-z0-9_.-]+`, or any other method or sub-path under `/export/` | 404 text `Not found` |
| `verify("export", token)` is null (bad signature, expired, wrong type such as a session token) | 410 JSON `{"error":"This download link is invalid or has expired. Create a new one in the planner."}` |
| Any feed fails | 502 JSON `{"error": "<FeedError message>"}`, or `{"error":"Could not reach Sessionize. Try the link again."}` for errors that are not FeedError |
| Success | 200 JSON (below) |

Success body (pretty-printed with 2-space indentation; `Content-Disposition: attachment; filename="<exportFilePrefix><YYYY-MM-DD of generatedAt>.json"`; `Cache-Control: no-store`):

```json
{
  "event": "<profile.name>",
  "generatedAt": "<ISO now>",
  "source": "Sessionize public API, fetched live when this file was downloaded",
  "sources": [{ "feed": "main", "url": "<feedUrl(main)>" }, … all four in priority order],
  "timeZone": "<profile.exportTimeZoneNote>",
  "counts": { "favorite": <n>, "interested": <n> },
  "sessions": [
    {
      "status": "favorite" | "interested",
      "feed": "<kind>",
      "sourceUrl": "<feedUrl(kind)>",
      "session": { …the raw session object from the feed, verbatim… },
      "speakers": [ …raw speaker objects for session.speakers, or {"id": "<id>"} if unresolved… ],
      "room": { …raw room object… } | {"id": <roomId>} | null,
      "categories": [ {"category": "<trimmed category title>", "item": "<item name>"} | {"id": <id>} ],
      "questionAnswers": [ {"question": "<question text or id as string>", "answer": <answerValue>} ]
    }
  ],
  "notFoundInFeeds": ["<selected ids not present in any feed>"]
}
```

- The user's selections are read at **download time**, not link-creation time.
- Feeds are walked in priority order. The first feed containing an id wins, the same as de-duplication.
- Only the feed fetch and the minimal shape check (`sessions` must be an array, otherwise `FeedError("Feed \"<kind>\": unexpected JSON shape")`) apply. The parser and merger are not used, and an umbrella placeholder the user somehow marked is still exported.
- `sessions` is sorted by `session.startsAt`, compared as strings (a missing value counts as `""`).
- Nothing is written to the store.

### 6.14 Layout engine (pure, shared by client and tests)

**Intent:** place a day's favorites in non-overlapping columns, like a calendar, and flag every overlap.

```
layoutDay(items: {id, startsAt, endsAt}[]) -> {id, start, end, col, cols, conflictsWith: id[]}[]
durationMinutes(startsAt, endsAt) -> int
durationBarPercent(startsAt, endsAt) -> number   // min(100, duration/60*100)
```

The algorithm is outlined in §9.6. `testdata/expected/layout-reference.json` gives a worked golden case.

### 6.15 HTTP layer and static shell

**Intent:** one origin serves the web app, the JSON API, auth and export, with uniform security headers.

- The route table is in §7.
- **Every** response, including static assets and error pages, carries the security headers of §11.2.
- JSON responses: `Content-Type: application/json; charset=utf-8` and `Cache-Control: no-store`.
- Paths not handled by the server are served as static assets: `/` is the app shell. Unknown static paths → 404.
- Request bodies on API routes are limited to a small size (implementation-defined, at most 64 KiB). Larger → `413 {"error":"request body too large"}`.
- `GET /healthz` → `200 {"status":"ok"}`, unauthenticated. This lets the evaluator check readiness without credentials, and it reveals nothing else.

### 6.16 Web client

**Intent:** a fast single-page experience. After the initial load, browsing, filtering, switching days and switching views never wait on the network. Marking is optimistic.

The client MAY be built with any technology: server-rendered with progressive enhancement, a SPA framework, plain JS or WASM. It MUST:
- load the full session summary list **once** per page load (and again after a refresh), then filter in memory;
- fetch session detail lazily when a detail sheet opens;
- keep the state machines of §9.1–§9.5;
- treat any `401` from the API as "signed out": show the sign-in screen;
- send the activity ping (§9.5);
- persist the Tracks selection on the device (for example `localStorage` key `kp_tracks`), surviving reloads; if storage is unavailable, the filter still works for the page view;
- meet the UI contract in `ui-spec.md`, including the accessibility names and test hooks.

---

## 7. HTTP API contract

All `/api/*` routes pass through the request guard (§6.9). Unless stated otherwise, success bodies are JSON and errors are `{"error": "<message>"}`.

| # | Method & path | Success | Errors |
|---|---|---|---|
| A1 | `GET /api/me` | 200 `{userId, username}` (both the normalized username) | 401 |
| A2 | `GET /api/sessions` | 200 `{lastImportAt: ISO \| null, sessions: SessionSummary[]}` ordered by `startsAt`, then `id` (plain string order). **If the store has no sessions, an import runs first (lazy first load).** | 401; 502 `{error: <public import error>}` if that lazy import fails |
| A3 | `GET /api/sessions/{id}` | 200 full session with all §4.2 fields: `{id, source, title, description, day, startsAt, endsAt, room, track, format, events, speakers, speakerText, slidesUrl, recordingUrl, links}` | 401; 404 `not found` (unknown id, or `{id}` is not valid percent-encoding) |
| A4 | `POST /api/import` | 200 `{added, updated, removed, total, lastImportAt}` | 401, 403; 502 `{error: <public import error>}` |
| A5 | `GET /api/selections` | 200 `[{id, status}]`, ordered by `createdAt` | 401 |
| A6 | `PUT /api/selections/{id}` body `{"status":"favorite"\|"interested"}`; an empty body or missing `status` means `favorite` | 204 | 401, 403; 413; 400 `invalid JSON body`; 400 `status must be favorite or interested`; 404 `unknown session`; 404 `not found` (bad encoding) |
| A7 | `DELETE /api/selections/{id}` | 204 (idempotent) | 401, 403; 404 `not found` (bad encoding) |
| A8 | `POST /api/ping` | 204 (the guard's usage touch is the whole effect) | 401, 403 |
| A9 | `POST /api/export` | 200 `{url, expiresAt}` | 401, 403 |
| A10 | `GET /api/notices` | 200 `[{id, title, text}]` | 401 |
| A11 | `POST /api/notices/{id}/seen`, where `id` matches `[a-z0-9-]{1,40}` | 204 | 401, 403; 404 `not found` (unknown id or pattern mismatch) |
| A12 | any other `/api/*` | — | 404 `not found` |
| P1 | `GET /` and static assets | 200 | 404 for unknown assets |
| P2 | `POST /auth/signin` | 200 `signed-in` (+ cookie) or 200 `unknown` | 400, 403, 413 (§6.8.3) |
| P3 | `POST /auth/register` | 201 `created` or 200 `signed-in` (+ cookie) | 400, 403, 413 (§6.8.4) |
| P4 | `GET\|POST /auth/logout` | 302 to `/` | — |
| P5 | `GET /admin` | 200 (admin) | 200 sign-in-required page; 403 page |
| P6 | `GET /export/{token}` | 200 attachment | 404, 410, 502 (§6.13) |
| P7 | `GET /healthz` | 200 `{"status":"ok"}` | — |

Notes:
- Path ids are percent-decoded once. Malformed escapes (for example `%E0%A4%A`) → 404 `not found`, never 500.
- The A6 checks run in this order: body size → JSON parse → status value → session existence → write.
- `HEAD` is accepted wherever `GET` is.

---

## 8. Error semantics

### 8.1 Error taxonomy

| Error | Raised by | Public message? | HTTP mapping |
|---|---|---|---|
| `FeedError(kind, reason)` | Feed source | **Yes**, verbatim | 502 in A2, A4, P6 |
| `FeedShapeError(kind)` | Parser, export shape check | **Yes**, verbatim | 502 |
| `EmptyImportError` | Importer | **Yes**, verbatim | 502 |
| `StoreError` | Store | No: generic message | 502 in A2/A4 (`Something went wrong. Please try again later.`); 500 `{"error":"Something went wrong. Please try again later."}` elsewhere |
| `UnknownSession` | Selections | Yes | 404 `unknown session` |
| `ValidationError(msg)` | HTTP layer | Yes | 400 |
| `PayloadTooLarge` | HTTP layer | Yes | 413 |
| `Unauthenticated` | Guard | Yes | 401 `unauthorized` |
| `ForbiddenOrigin` | Guard | Yes | 403 `forbidden` |
| `NotFound` | Router | Yes | 404 `not found` |
| `InvalidUsername` | Sign-in | Yes, fixed copy | 400 (§6.8.1) |
| Unexpected exception | anywhere | **No** | Logged with detail; generic message to the user |

**Public-message rule:** only messages that start with `Feed "` or `Import produced` (that is, the three import error types) are passed to users verbatim. Every other server error shows the generic `Something went wrong. Please try again later.` and the real message is logged.

### 8.2 Propagation between components

| From → To | Contract |
|---|---|
| Feed source → Importer | Any feed failure aborts the import **before** any write. The store is unchanged, and `lastImportAt` is unchanged. |
| Parser → Importer | `FeedShapeError` aborts the import as above. Individual sessions with bad times are **skipped silently** (not an error). |
| Importer → Scheduled refresh | Errors are logged and swallowed; the job reports `refresh failed: <message>`. |
| Importer → A2 (lazy) | Errors become 502 with the public message. The client shows `Could not load the schedule: <message>`. |
| Importer → A4 | Errors become 502 with the public message. The client toasts `Refresh failed: <message>`. |
| Usage tracker → Guard | Errors are swallowed and logged. The request proceeds. |
| Notices → client | Any failure (network, non-2xx) is ignored silently by the client. The app keeps working. |
| Selections → client | Any failure (network, non-2xx other than 401) → the optimistic change is rolled back and the toast `Could not save. Check your connection and try again.` is shown. |
| Detail (A3) → client | Failure → the sheet keeps the header block and shows `Could not load details.` |
| Export (A9) → client | Failure → the sheet shows `Could not create a link. Check your connection and try again.` and an empty URL field. |
| Token service → everything | Invalid tokens are `null`, never exceptions. Callers map null to 401 or 410, depending on context. |
| Any API 401 → client | The client switches to the sign-in screen. The in-flight action is abandoned without a toast. |

### 8.3 Logging

Server logs MUST include the real error for every generic message. Logs MUST NOT contain tokens, cookies, the token secret or full feed bodies. User ids (usernames) MAY be logged.

---

## 9. State machines and algorithms

### 9.1 Client application lifecycle

```
          ┌──────────┐  GET /api/me
 load ──▶ │ Booting  │──────────────┬──────────────────────────┐
          └──────────┘   401/network│                    200    │
                                    ▼                           ▼
                             ┌────────────┐          ┌──────────────────────┐
                             │  SignedOut │          │ Loading (parallel):  │
                             │ (sign-in   │          │  GET /api/sessions   │
                             │  screen)   │          │  GET /api/selections │
                             └────────────┘          └─────────┬────────────┘
                                   ▲                           │ both settled
                                   │ any API 401               ▼
                                   └──────────────────  ┌─────────────┐
                                                        │   Ready     │──▶ fetch notices (fire-and-forget)
                                                        └─────────────┘
```

- In Booting, the header shows only the brand.
- On entering Ready, the header shows the download button, the username and `Sign out`.
- If sessions fail with a non-401 error, the app is still Ready but with an empty list, and the count line shows `Could not load the schedule: <error or status>`.
- If selections fail with a non-401 error, start with no marks and show no error.
- Marks are applied before the first render, so the user never sees the list flash unmarked.

### 9.2 Mark state per session (client, optimistic)

States: `none`, `favorite`, `interested`. The event `tap(kind)` comes from a ★ or ✓ control in the list or in the detail sheet.

```
next = (current == kind) ? none : kind
apply(next) and re-render everything that shows marks
request: next ? PUT /api/selections/{id} {"status": next} : DELETE /api/selections/{id}
on non-2xx or network error (except 401): apply(previous) and toast "Could not save. Check your connection and try again."
on 401: switch to the sign-in screen
```

| current \ tap | ★ favorite | ✓ interested |
|---|---|---|
| none | favorite (PUT favorite) | interested (PUT interested) |
| favorite | none (DELETE) | interested (PUT interested) |
| interested | favorite (PUT favorite) | none (DELETE) |

Rapid taps on the same session are allowed. Each tap computes its change from the state current at that moment. Rollback restores the state from just before *that* tap.

### 9.3 Browse filter pipeline

Inputs: `day`, `allDays` (checkbox), `q` (search text), `trackSelect` (single-track dropdown), `eventSelect`, `trackFilter` (the multi-select Tracks set).

```
q' = lowercase(trim(q))
effectiveTrackSelect = (day ∈ trackDays) ? "" : trackSelect      // the dropdown is hidden and ignored on track days
keep s if all of:
  allDays or s.day == day
  effectiveTrackSelect == "" or s.track == effectiveTrackSelect
  trackFilter is empty or s.day ∉ trackDays or s.track ∈ trackFilter
  eventSelect == "" or eventSelect ∈ s.events
  q' == "" or lowercase(s.title) contains q' or lowercase(s.speakerText) contains q'
order = server order (startsAt, then id)
render the first 400; if more matched, append "Showing the first 400. Narrow the search to see more."
count line = "<n> session" + ("" if n == 1 else "s"), where n = the number matched (not the number rendered)
zero matches → the empty row "No sessions match."
```

Dropdown options are rebuilt every time sessions load:
- Tracks: distinct `track` values sorted by plain code-unit order, under the first option `All tracks`.
- Events: distinct values of every `events` entry sorted by code-unit order, under the first option `All co-located events`.
- A previously chosen value is kept if it still exists, otherwise reset to "all".

Golden values: 31 track options, 12 event options (`testdata/expected/golden.json`).

### 9.4 Tracks sheet and scroll anchoring

The Tracks sheet lists every track that occurs on **any** track day. Sort is case-sensitive `localeCompare`, ignoring leading non-letter, non-digit characters (`⚡ Lightning Talks` sorts under L). Each row shows the number of sessions of that track on the **currently selected day**. Rows with 0 are visually dimmed but still selectable. The golden order (28 tracks) is in `golden.json` → `tracksSheetOrder`.

**Anchor algorithm.** Intent: when the user narrows or widens the list with the sheet open, the part of the schedule they were looking at stays where it was.
1. **On open:** find the *mid-screen card*: the first rendered card whose bottom edge is at or below half the viewport height, or else the last card. Record `anchor = {startsAt: card.startsAt, top: card's viewport top}`.
2. **On every checkbox change and on "Show all tracks":** persist the set, re-render the list, update the FAB label, then find the target card: the first card whose `startsAt ≥ anchor.startsAt` (string comparison), or else the last card. Scroll the window by `target.top - anchor.top`, clamped to ≥ 0.
3. **On close** (✕, `Done`, backdrop tap or Escape): discard the anchor.

FAB visibility: shown only when `view == Browse` and `day ∈ trackDays`. Label: `Tracks`, or `Tracks (<n>)` when n > 0 tracks are selected (in which case it is also styled active). While the FAB is visible, the single-track dropdown is hidden.

### 9.5 Other client state

**View and day navigation.** `view ∈ {browse, mine}` (initially `browse`) and `day` (initially *today* in the conference time zone if it is one of the profile days, otherwise the first day).
- Browse scroll positions are remembered per *browse key* (the `day`, or `all` when All days is on).
- Leaving Browse (to another day or to My schedule) saves `scrollY` under the current key.
- Entering Browse, or changing day while in Browse, restores the saved position for the new key (default 0).
- Entering My schedule, or changing day while in My schedule, scrolls to the top.
- Tapping the active view tab does nothing.

**My-schedule tab badge.** Count only marks whose session exists in the loaded list. The badge is `"<f>★"` and `"<i>✓"` joined by a space, with each part omitted when its count is 0, and empty when both are 0. Example: `6★ 3✓`.

**Detail sheet.**
```
Closed ──open(id)──▶ Loading ──200──▶ Loaded
                        │  └─error──▶ Failed ("Could not load details.")
open(other id) while Loading: the late response for the earlier id is ignored
close (✕ | backdrop | Escape) ──▶ Closed (openId := null)
```
The header block (title, When, Room, Track, Event(s), Format and mark buttons) renders immediately from the summary. The description, links and speakers come from A3. The mark buttons in the sheet stay in sync with list marks.

**Refresh button.** `Idle → Busy` (button disabled, label `Refreshing…`) → on success: toast `Updated: <a> added, <u> changed, <r> removed (<t> total)`, reload the sessions (A2) and re-render. On a non-2xx response: toast `Refresh failed: <error>`. On a network error: toast `Refresh failed.` Then back to `Idle` (enabled, label `Refresh schedule`).

**Export sheet.** On open: URL field `Creating link…`, expiry text empty, then call A9. On success: the field holds the URL and the expiry reads `Valid for 5 minutes, until <HH:MM> Salt Lake City time.` (24-hour, conference time zone). On failure: the field is empty and the expiry slot shows the error copy (§8.2). The copy button acts only when the field holds an `https://` URL, except that `http://localhost` and `http://127.0.0.1` are allowed in development. It copies to the clipboard (falling back to select-and-copy) and toasts `Link copied`.

**Notice box.** Fetch A10 after Ready. If it is non-empty, show one box: title = the first notice's title, then one paragraph per notice text. **Immediately** POST A11 for each shown notice, in order (shown means seen, even if not acknowledged). `Got it` hides the box. All errors are ignored.

**Activity ping.** `lastPing` starts at page load (the load's own API calls already count as activity). On `pointerdown`, `keydown`, `scroll` or `input` (captured, passive) and on `visibilitychange` to visible: if `now - lastPing ≥ 60 s`, set `lastPing = now` and send `POST /api/ping` (fire-and-forget, keep-alive, errors ignored).

**Toast.** A single slot. A new toast replaces the current one and restarts its 3 s timer.

**Escape key.** Closes the detail sheet and the Tracks sheet.

### 9.6 Layout engine algorithm

Input items are one day's favorites. For each item, `start` = the minutes of `startsAt`. `end` = 1440 if the `endsAt` date is later than the `startsAt` date, else `max(start, minutes(endsAt))`.

```
sort rows by: start asc, then duration desc, then id asc (string)
group = []; groupEnd = -1
for r in rows:
    if group non-empty and r.start >= groupEnd: flush(group)
    if group empty: groupEnd = r.end
    group.append(r); groupEnd = max(groupEnd, r.end)
flush(group)

flush(group):
    colEnds = []
    for r in group (in order):
        col = first index i with colEnds[i] <= r.start, else append a new column
        colEnds[col] = r.end
        r.col = col
    for r in group:
        r.cols = len(colEnds)
        r.conflictsWith = ids of the other rows o in the group with r.start < o.end and o.start < r.end
```

Notes:
- Back-to-back sessions (`a.end == b.start`) neither conflict nor share a group.
- `cols` is per group, so an unrelated session later in the day spans the full width.
- `conflictsWith` is a set; its order is not significant.
- Rendering: the grid spans `lo = min(480, floor(minStart/60)*60)` to `hi = max(1080, ceil(maxEnd/60)*60)` minutes. Hour lines are labelled `HH:00` from `lo` to `hi` inclusive, at `(m - lo) * 1.3` px. A block sits at `top = (start - lo) * 1.3` px with `height = max(20, (end - start) * 1.3 - 2)` px, `left = col/cols` and `width = 1/cols`. A block shorter than 40 px is the single-line "short" variant. A block with a non-empty `conflictsWith` uses the conflict style.
- `durationMinutes` = `max(0, end - start)`, with the same 24:00 rule. `durationBarPercent = min(100, durationMinutes / 60 * 100)`.

### 9.7 Import diff (server)

```
existing = map id -> stored record (all §4.2 fields)
for s in incoming:
    if s.id ∉ existing: added++, write s
    elif record(s) != existing[s.id]: updated++, write s
    else: no-op
for id in existing − incoming ids: removed++, delete id
write meta(lastImportAt = now, lastImportResult = {added, updated, removed, total = |incoming|})
```

The comparison is semantic: arrays and objects are compared by value, and `links` key order follows the fixed order, so a re-import of identical data always gives `updated = 0`.

### 9.8 Sign-in screen (client)

```
            ┌──────────────────────────── Back (username kept, field focused and selected) ──┐
            ▼                                                                               │
 ┌──────────────────┐ Continue  ┌──────────┐ 200 unknown  ┌──────────────────────────┐      │
 │ Form             │──────────▶│ Checking │─────────────▶│ Confirm(normalized name) │──────┘
 │ (username field) │           └────┬─────┘              └────────────┬─────────────┘
 └──────────────────┘                │ 200 signed-in                   │ Create
      ▲      ▲                       ▼                                 ▼
      │      │ 400 → inline error  ┌──────────┐ 201 / 200        ┌──────────┐
      │      └─────────────────────│ Signed in│◀─────────────────│ Creating │
      │   network/5xx → Form +     └──────────┘                  └────┬─────┘
      │   "Could not sign in…"     → load the app (§9.1),             │ error → stay in Confirm,
      │                              or go to /admin if next=/admin   │ show the error line
      └───────────────────────────────────────────────────────────────┘
```

- **Validation:** the client MAY validate the username before sending, using the same rule and message as §6.8.1. The server is authoritative.
- **Busy states:** while Checking or Creating, the active button is disabled, so a double tap cannot send twice.
- **Enter key:** submits the form in Form state, and means Create in Confirm state.
- **Errors:** 400 shows the server's message inline under the field (an alert region). Network errors and 5xx show `Could not sign in. Check your connection and try again.` In Confirm state these errors appear under the buttons.
- **Signed in:** the client continues into Loading (§9.1) without asking again. A full page reload is acceptable.

---

## 10. User interface

The UI is specified in **`ui-spec.md`**. That specification is normative for layout, copy, visual tokens, interaction, accessibility names and test hooks.

---

## 11. Security and privacy requirements

### 11.1 Identity and session
- **There is no authentication.** Anyone can sign in as any existing username, and anyone can find out whether a username exists. This is a deliberate decision for this evaluation-oriented application (§1.4, §6.8). A deployment MUST NOT be used to hold sensitive data. The UI MUST NOT invite people to use an email address or real name as their username. The sign-in screen's help text says that there is no password.
- What still applies:
  - all `/api/*` requests require a valid session token (§6.9);
  - `/export/{token}` requires a valid export token;
  - `/admin` requires a signed-in user listed in `PLANNER_ADMIN_USERS`.
- Cookies are HttpOnly, Secure (except localhost development), SameSite=Lax.
- Token types are not interchangeable (§6.7). A session token used as an export token → 410. An export token used as a session → 401.
- The post-sign-in destination is restricted to the planner or `/admin` (no open redirect).

### 11.2 Response headers (every response)

```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: same-origin
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline';
  img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'none';
  form-action 'self'; frame-ancestors 'none'
```

The CSP may be **tightened** but not loosened. In particular, `script-src` MUST NOT allow `'unsafe-inline'` or `'unsafe-eval'` or any third-party origin. If the chosen framework requires an inline bootstrap, use a hash or nonce.

### 11.3 CSRF

State-changing API requests, `POST /auth/signin` and `POST /auth/register` require `Origin` to equal the app origin (§6.9, §6.8.2). The `SameSite=Lax` cookie is the second layer.

### 11.4 Output safety
- Every feed-derived string is escaped (or set as text) in HTML. Feed descriptions are shown as **plain text** with preserved line breaks; HTML in feeds is never interpreted.
- Only absolute `https:` URLs are rendered as links. They open in a new tab with `rel="noopener noreferrer"`. The client re-checks the scheme even though the server already filtered it.
- Usernames are shown as text (escaped), never as HTML.

### 11.5 User isolation
- Every selection and notice operation is scoped to the authenticated `userId`. No API takes a user id as input.
- An export token encodes its `uid`, and only that user's selections are exported.
- Usernames differing only in case or surrounding whitespace are the **same** user. Anything else is a different user.

### 11.6 Privacy
- Usage data is limited to the username, creation and last-seen times, the visit count, and activity timestamps.
- No analytics scripts, no third-party requests from the browser (CSP `connect-src 'self'`).

### 11.7 Robustness
- Malformed percent-encoding, oversized bodies, invalid JSON, unknown routes and bad tokens produce the specified 4xx, never 500.
- Feed timeouts bound outbound calls (20 s).

---

## 12. Configuration and deployment handoff

**Intent:** the evaluator runs the holdout end-to-end tests against the builder's **deployed** application, with live network connections. Nobody hands over any secrets. The only secret, the token signing key, is created and stored by the application itself (§12.3). The evaluator never needs it: they get sessions by signing in and download links by pressing the download button, like any user. Because there is no identity provider, no OAuth registration or test accounts are needed either: the evaluator simply invents usernames. The configuration surface and the handoff steps MUST still be explicit and identical across implementations.

### 12.1 Configuration surface

The implementation MUST read the following settings from its platform's normal configuration mechanism (environment variables, a secret store, or a config file outside the repository). The names below are canonical. If a platform cannot use these exact names, the builder documents the mapping in `HANDOFF.md`.

| Name | Secret? | Required | Meaning |
|---|---|---|---|
| `PLANNER_PUBLIC_ORIGIN` | no | yes | Public origin, for example `https://planner.example.com`. Used for the Origin check and export URLs. |
| `PLANNER_TOKEN_SECRET` | **yes** | no: **generated automatically** (§12.3) | Token signing key, at least 32 random bytes. Lives in the platform's secret store. Normally never set by hand; an operator MAY pre-set it. |
| `PLANNER_ADMIN_USERS` | no | no | Comma-separated usernames allowed to see `/admin` |
| `PLANNER_FEED_BASE_URL` | no | no | Default `https://sessionize.com/api/v2`. Point it at a static server hosting `testdata/feeds` to run against the frozen data. |
| `PLANNER_NOTICES` | no | no | JSON array of notice definitions (§4.6) |
| `PLANNER_REFRESH_CRON` / `_FROM` / `_UNTIL` | no | no | Scheduled refresh (§6.6) |
| `PLANNER_ENABLE_TEST_HOOKS` | no | no | `true` enables `PLANNER_TEST_NOW`. MUST default to false. |
| `PLANNER_TEST_NOW` | no | no | Fixed server time (ISO) when test hooks are enabled |

### 12.2 Builder deliverables for the handoff

1. **`.env.example`** (or the platform equivalent) listing every name above with placeholders and no real values.
2. **`HANDOFF.md`**, which states:
   - how to deploy or start the application on its target platform with one command;
   - where and how to set the non-secret settings (for example `export` in a shell, `wrangler.toml` vars, app settings, AWS SSM, a `.env` file outside git);
   - where the generated token signing key is stored, and how to **rotate** it (delete it and restart or redeploy, §12.3);
   - how to reset the store to empty (for repeatable runs), and whether the reset also removes users and selections;
   - how to point the app at the frozen feeds (`PLANNER_FEED_BASE_URL`) and how to serve them;
   - how to trigger the scheduled refresh manually;
   - a readiness check (`GET /healthz`).
3. **Secrets never in git.** Committed config holds only non-secret defaults. There is no built-in or default signing key anywhere in the code or config; the key only ever comes from the secret store (§12.3).
4. **A local mode** that runs with the frozen feeds and a fixed clock, used by the synthetic end-to-end tests (`synthetic-e2e.md`).

### 12.3 Token signing key lifecycle

**Intent:** a fresh deployment just works, with no secret for anyone to generate, paste or leak. Restarts and redeploys keep the same key, so people stay signed in and download links keep working. Rotation is one documented action.

**Where it lives.** Under the name `PLANNER_TOKEN_SECRET` in the platform's **secret store**: for example Cloudflare Workers secrets, AWS Secrets Manager or SSM SecureString, Azure Key Vault, GCP Secret Manager, or Kubernetes Secrets. For a laptop or local deployment it lives in a file outside the repository, readable only by the app's user (mode `0600`), at a path that `HANDOFF.md` documents.

**On every deploy or start:**
1. **The key exists and is at least 32 bytes:** use it.
2. **The key is absent:** generate 32 or more bytes from a cryptographically secure random source, store them in the secret store, then use them. Log one line, `token signing key generated`, but **never** the key.
3. **The key exists but is shorter than 32 bytes or unreadable:** refuse to start, with an error naming `PLANNER_TOKEN_SECRET`. Don't silently replace it, because that would sign everyone out without anyone deciding to.

**Generation timing.** Generation MAY happen in the deploy step (create-if-absent before the app starts) or in the running app at startup, whichever the platform allows. For example, a platform whose running code can't write secrets uses the deploy step.

**Race safety.** Generation MUST be create-if-absent. If several instances start at once, they all end up using **one** key: after writing, re-read and use whatever the store holds.

**Persistence.** The key survives restarts, redeploys and code updates, and it MUST NOT be regenerated while it exists.

**Rotation.** Delete the key from the secret store (or set a new value), then restart or redeploy. A new key is used. Every session cookie becomes invalid, as does every outstanding download link. Marks and users are unaffected.

**Secrecy.** The key is never logged, returned by any endpoint, written into the store's normal data, or committed.

**Tests.** Component tests MAY inject a fixed key directly into the token service. Local mode uses the same create-if-absent logic as production, with a file-based store.

### 12.4 Evaluator responsibilities (for information)

The evaluator provides the deployment target, chooses the admin username(s), hosts the frozen feeds for frozen mode, and runs `holdout-e2e.md`. The evaluator does **not** create, supply or need the token signing key.

---

## 13. Non-functional requirements

| Area | Requirement |
|---|---|
| Responsiveness | After the initial load, filtering 857 sessions on a mid-range phone feels instant (< 100 ms per keystroke). Mark changes render before the network reply. |
| Initial load | `GET /api/sessions` with 857 summaries SHOULD be < 400 KB uncompressed. The client MUST NOT download descriptions for the list. |
| Lazy first import | The first ever `GET /api/sessions` on an empty store may take as long as the feed fetch (≤ 20 s timeout). Later loads come from the store. |
| Mobile | Works from a viewport width of 320 px. All tap targets are ≥ 44 × 44 px. Respects the safe-area inset at the bottom (FAB). |
| Desktop | Usable at 1280 px and wider; content stretches. No separate desktop design is required (see screenshots 17 and 18). |
| Dark mode | Follows `prefers-color-scheme` with the token set in ui-spec §U1. |
| Browsers | Current evergreen Chrome, Safari (iOS and macOS) and Firefox. |
| Accessibility | Every control has an accessible name. Toggles expose pressed state. Sheets are dialogs. The toast and notice are live regions (ui-spec §U14). |
| Persistence | Marks survive server restarts, redeploys and re-imports. |
| Concurrency | Two simultaneous imports may both run; the last writer wins and the result is still consistent. Concurrent mark changes from two devices: the last write wins. |
| Observability | The server logs import outcomes (`added/updated/removed/total`), scheduled-refresh outcomes and every generic-error cause. |

---

## 14. Development process: test-driven, red → green

The implementation is built **test-first**:

1. Pick the next behaviour from `integration-tests.md` (or a smaller unit test you derive from it).
2. **Write the test first** and run it. It MUST fail (**red**), and it should fail for the right reason: an assertion about the missing behaviour, not a typo. A failing import of a not-yet-written module is acceptable at the very start of a component; after that, prefer stubs so the failure is an assertion.
3. Write the **minimum** code that makes it pass (**green**).
4. Refactor while green.
5. Repeat. Commit at green points. Committing a red test on its own, before the implementation, is encouraged but not required.

Guidance:
- Build from the inside out: pure components first (parser §6.3, merger §6.4, layout §6.14, token service §6.7, username rules §6.8.1), then the store, importer, users and sign-in, API and client, then the synthetic end-to-end tests.
- Use the **ports** (§5): fixed clock, frozen feeds served over HTTP, throwaway store. Tests MUST NOT call the live Sessionize API.
- Golden files in `testdata/expected/` are the oracle for the parser, merger and layout tests. Don't regenerate them from your own implementation.
- All tests run with one command, documented in the README, and pass on a clean checkout.
- Keep the test IDs (`IT-…`, `SE-…`) from the catalogue in test names, so coverage can be audited.

---

## 15. Acceptance

The implementation is complete when:
1. every test in `integration-tests.md` exists (by ID) and passes;
2. every scenario in `synthetic-e2e.md` passes against the locally running system with fakes;
3. the handoff deliverables of §12.2 exist;
4. the evaluator's holdout run (`holdout-e2e.md`) passes against a real deployment.
