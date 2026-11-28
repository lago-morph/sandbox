# Conference Planner: Synthetic End-to-End Scenarios (builder-run)

Companion to `spec.md` and `ui-spec.md`. These scenarios exercise the **whole system** (real server, real store, real client in a real browser) with only the schedule feeds served from frozen data. They prove that the units work together **before** the evaluator runs the separate holdout acceptance suite against a real deployment.

The scenarios are described in words. The builder automates them with any browser-automation tool (Playwright, Selenium, Cypress, WebDriver and so on), adds them to the test suite under their IDs (`SE-01` …), and, following spec §14, writes each one before the feature it covers is finished.

---

## Environment for every scenario

- The application runs locally in its **local mode** (spec §12.2 item 4):
  - `PLANNER_FEED_BASE_URL` points at a local static server hosting `testdata/feeds/` at `/<code>/view/All`. This is FEED-SERVER from `integration-tests.md`; some scenarios use its failure switches.
  - Sign-in is the built-in username flow (spec §6.8); nothing is faked.
  - A fresh, empty store at the start of each scenario unless the scenario says otherwise.
  - `PLANNER_ADMIN_USERS=admin`.
  - `PLANNER_NOTICES` is set per scenario (default: no notices).
- The browser is a mobile emulation (390×844, touch). It runs with the **browser clock fixed** at Tue 10 Nov 2026 10:00 conference time (`2026-11-10T17:00:00Z`) unless stated. Server test hooks are enabled, with `PLANNER_TEST_NOW` set to the same instant where server time matters.
- Elements are located by role and accessible name, or by the `data-testid` hooks in ui-spec §U15.
- "Sign in as X" means: open `/`, type X into `Username`, press `Continue`, and, if the Create/Back step appears, press `Create “X”`. The test then lands in the app. "Sign in" without a name means "sign in as `alice`".

---

## SE-01: First visit, sign-in and first load

1. Open `/` with no cookies. **Expect** the sign-in screen: the heading `KubeCon + CloudNativeCon NA 2026`, the tagline, the focused `Username` field, the help text, and the `Continue` button. The app sections are not visible.
2. Type `Alice` and press Enter. **Expect** the Create/Back step reading `There's no user called “alice” yet.`, with `Create “alice”` focused.
3. Press `Create “alice”`. **Expect** the app, with the header showing `alice` and `Sign out`, and the download button visible.
4. **Expect** the `Tue 10` tab active, `Browse` active, the count line `193 sessions`, and the first card's time `07:30–18:00` (Registration). The footer shows `Times: Salt Lake City (MST)` and `Last updated Tue 10:00`.
5. **Expect** the feed server to have received exactly one request per feed (the lazy first import).

## SE-02: Browsing days and the All days view

1. Sign in as `alice`.
2. Tap each day tab in turn. **Expect** the counts Sun 44, Mon 292, Tue 193, Wed 207, Thu 121.
3. On Mon 9, **expect** the track dropdown to be visible and the Tracks button to be absent. On Tue 10, **expect** the opposite.
4. Tick `All days`. **Expect** `857 sessions`, at most 400 cards, the overflow row `Showing the first 400. Narrow the search to see more.`, and every time line prefixed with its day label (the first card starts `Sun 8 `).

## SE-03: Search

1. Sign in, tick `All days`, type `opentelemetry` into the search box. **Expect** `25 sessions`, and that every visible card's title or speaker line contains "opentelemetry" (case-insensitive).
2. Change the search to `  EBPF  `. **Expect** `12 sessions`.
3. Change it to `zzzz-no-match`. **Expect** `0 sessions` and the row `No sessions match.`
4. Clear the search. **Expect** `857 sessions`.

## SE-04: Dropdown filters

1. Sign in, go to Mon 9, choose event `FluxCon`. **Expect** `12 sessions`, and that the card for `Flux After 10 Years: GitOps for Humans and Agents` shows a where-line ending `· FluxCon`.
2. Choose track `CNCF-hosted Co-located Events` as well. **Expect** the count to be at most 12, and every card to still be a FluxCon card.
3. Reset both to "all". **Expect** `292 sessions`.

## SE-05: Mark a session and see it everywhere

1. Sign in as `alice` on Tue 10. On the card `Welcome + Opening Remarks`, tap the favorite toggle.
2. **Expect** immediately: the toggle shows `★` with name `Remove favorite` and pressed state, the card has the favorite styling (`data-mark="favorite"`), and the My schedule badge reads `1★`.
3. Tap the interested toggle on `Tracing at Scale: Running a 16 Billion Spans/Hour Pipeline at Nubank`. **Expect** the badge `1★ 1✓` and the green card styling.
4. Reload the page. **Expect** both marks restored and the same badge.
5. On the Tracing card, tap the favorite toggle. **Expect** it to switch from interested to favorite (one state per session) and the badge `2★`.
6. Tap the favorite toggle on the same card again. **Expect** no mark and the badge `1★`.
7. Reload. **Expect** the server state to match: `Welcome + Opening Remarks` favorite, Tracing unmarked.

## SE-06: Optimistic marking with a server failure

1. Sign in. Make the selections endpoint fail: stop the store, or have the automation tool abort requests to `/api/selections/*`.
2. Tap a favorite toggle. **Expect** the mark to appear and then revert, and the toast `Could not save. Check your connection and try again.` to be visible for about 3 s.
3. Restore the endpoint and tap again. **Expect** the mark to stick and no toast.

## SE-07: My schedule grid and conflicts

1. Sign in. Favorite these five Tuesday sessions: `1302801`, `1233585`, `1250326`, `1294771`, `1205589` (through the UI or the API).
2. Open `My schedule` on Tue 10. **Expect** five grid blocks. The three at 11:30 have `data-conflict="true"` and `data-cols="3"` with columns 0, 1, 2 assigned per `layout-reference.json`. The 09:00 and 14:50 blocks are non-conflicting and full-width (`data-cols="1"`).
3. **Expect** hour labels `08:00` to `18:00`.
4. **Expect** the `09:00` block (31 min) to show time and title on one line (short variant).
5. Tap the `14:50` block. **Expect** the detail sheet for that session.
6. Switch to Thu 12. **Expect** `No favorites for this day yet. Tap ☆ in Browse to plan what to attend.`
7. Mark a Tuesday session as **interested** only. **Expect** it absent from the grid.

## SE-08: Session detail

1. Sign in, search `Tracing at Scale`, tap the card body.
2. **Expect** a dialog named after the title, with `When` `Tue 10, 14:50–15:20 (Salt Lake City)`, `Room` `Salt Palace | Level 1 | Grand Ballroom ACE`, `Track` `Observability`, the buttons `☆ Favorite` and `✓ Interested`, then (after loading) a `⬇ Slides` link that opens in a new tab with an `https://` href and `rel` containing `noopener`, the description as text, and a `Speakers` list.
3. Tap `✓ Interested` in the sheet. **Expect** it to become primary-styled, and after closing, the list card to show the interested state.
4. Close with `✕`, reopen, then close with Escape, reopen, then close by tapping the backdrop. All three close it.
5. Open a co-located session (`1269558`). **Expect** `Event` `FluxCon` and `Format` `Breakout Session` rows.
6. Make `GET /api/sessions/<id>` fail and open a session. **Expect** the header rows and `Could not load details.`

## SE-09: Tracks sheet filter and anchoring

1. Sign in on Tue 10 and scroll about two thirds down the list. Note the session at mid-screen.
2. Tap `Tracks`. **Expect** a dialog `Tracks` with 28 rows in the `tracksSheetOrder` order (`🚨 Contribfest` sits between `Connectivity` and `Data Processing + Storage`). The counts are for Tue (`AI Inference + Agentic` 14), and `Application Development + Delivery` shows 0, dimmed.
3. Tick `Security`. **Expect** the list behind the sheet to update immediately to 7 sessions, the FAB to read `Tracks (1)` styled active, and the card nearest the noted time to stay at the same vertical position (within 1 card height).
4. Tick `Observability`. **Expect** 14 sessions and `Tracks (2)`.
5. Tap `Done`, switch to Wed 11. **Expect** the filter still applied (Wed counts: Security plus Observability sessions only).
6. Switch to Mon 9. **Expect** all 292 sessions (the Tracks filter does not apply on non-track days) and no FAB.
7. Reload. **Expect** the selection remembered (`Tracks (2)` on Tue).
8. Open the sheet, tap `Show all tracks`. **Expect** all boxes cleared, `193 sessions`, and FAB `Tracks`.

## SE-10: Scroll memory

1. Sign in on Tue 10 and scroll down about 3000 px.
2. Switch to Wed 11. **Expect** it at the top. Scroll 1000 px.
3. Switch back to Tue 10. **Expect** the previous position (±50 px).
4. Open My schedule, then return to Browse. **Expect** Tue's position restored.

## SE-11: Refresh schedule

1. Sign in (the store is seeded by the first load).
2. Change FEED-SERVER so main has one session title changed.
3. Tap `Refresh schedule`. **Expect** the button disabled with `Refreshing…`, then the toast `Updated: 0 added, 1 changed, 0 removed (857 total)`, the button restored, and the changed title visible in the list without a reload.
4. Make the `colocated` feed return 503 and tap refresh. **Expect** the toast `Refresh failed: Feed "colocated" failed: HTTP 503` and the list unchanged.

## SE-12: Marks survive a schedule change

1. Sign in, favorite `1302801`.
2. Change FEED-SERVER to drop `1302801` and refresh. **Expect** `0 added, 0 changed, 1 removed (856 total)`. The card is gone, the My schedule badge no longer counts it, and the Tue grid lacks it.
3. Restore the feed and refresh. **Expect** `1 added`, and the session back **with its favorite mark**.

## SE-13: Download link

1. Sign in, favorite `1302801`, mark `1239823` interested.
2. Tap the header download button. **Expect** a dialog `Download my sessions` whose field shows `Creating link…` and then an URL under `/export/`, with the expiry line `Valid for 5 minutes, until 10:05 Salt Lake City time.`
3. Tap `Copy link`. **Expect** the toast `Link copied` and the clipboard holding the URL (grant clipboard permission in the automation).
4. In a **separate browser context with no cookies**, fetch the URL. **Expect** a JSON attachment named `kubecon-na-2026-my-sessions-2026-11-10.json` with `counts {favorite:1, interested:1}` and two sessions in time order.
5. Advance the server clock by 6 minutes and fetch again. **Expect** 410 and the expiry error JSON.

## SE-14: "What's new" for returning users only

1. Configure a notice `{id:"n1", since:"2026-11-10T16:00:00Z", title:"What's new", text:"Try the download link."}`. Seed the store so that user `bob` exists with `createdAt` `2026-11-09T12:00:00Z`.
2. Sign in as `bob`. **Expect** a notice card showing `What's new`, `Try the download link.` and a `Got it` button. Tap `Got it`. **Expect** it hidden.
3. Reload. **Expect** no notice.
4. In a new browser context, sign in as `bob` again (second device). **Expect** no notice.
5. Sign in as the brand-new `carol`. **Expect** no notice.

## SE-15: Two users are isolated

1. In browser context 1, sign in as `alice` and favorite `1302801`.
2. In context 2, sign in as `bob`. **Expect** no marks. Favorite `1205589`.
3. In context 1, reload. **Expect** only `1302801` marked.
4. Use bob's export link. **Expect** only `1205589`.

## SE-16: Sign-out and expired session

1. Sign in as `alice`, then tap `Sign out`. **Expect** the sign-in screen. Navigating back to `/` still shows the sign-in screen.
2. Sign in again, then delete the session cookie in the automation tool and tap a favorite toggle. **Expect** the sign-in screen and no toast.

## SE-17: Username sign-in flow

1. Fresh store. Type `alcie` (a typo) and press `Continue`. **Expect** `There's no user called “alcie” yet.` with `Create “alcie”` and `Back`.
2. Press `Back`. **Expect** the form again with `alcie` still in the field, focused and selected. Type `alice` (replacing the selection) and press `Continue`. **Expect** the Create/Back step for `alice`. Press `Create “alice”`. **Expect** the app.
3. Verify through the store or `/admin` that **no** user `alcie` was created.
4. Sign out. Type ` ALICE ` and press `Continue`. **Expect** to go straight into the app with no Create step, the header showing `alice`, and alice's marks present.
5. Sign out. Type `alice smith` and press `Continue`. **Expect** the inline error `Use 2–32 letters, digits, dots, dashes or underscores, starting with a letter or digit.`, the field marked invalid, and no request creating a user. Type `a` → same error. Type `alice@example.com` → same error.
6. Make `/auth/signin` fail at the network level (the automation tool aborts it). Press `Continue`. **Expect** `Could not sign in. Check your connection and try again.` and the form still usable.
7. In context 1, reach the Create step for `dave` without pressing Create. In context 2, sign in as `dave` (creating it). Back in context 1, press `Create “dave”`. **Expect** to enter the app as `dave` (register is idempotent) and to see context 2's marks for dave.
8. Double-tap `Continue` quickly. **Expect** exactly one `/auth/signin` request (the button is disabled while busy).

## SE-18: Admin page

1. Open `/admin` with no cookie. **Expect** `Sign in required` with a `Sign in` button. Press it. **Expect** the sign-in screen at `/?next=/admin`. Sign in as `admin` (create it). **Expect** to land on `/admin` (the `next` round trip) and see `Usage`, `Registered users` and `Used the app 3 or more times`.
2. Sign in as `alice` and open `/admin`. **Expect** HTTP 403 and `Admin access required`.
3. With only `alice` and `admin` created, **expect** `Registered users` = 2.
4. Open `/?next=https://evil.test` and sign in as `alice`. **Expect** to stay on the planner.

## SE-19: Visit counting through the UI

1. Sign in as `alice` at T0. Move the server clock forward 20 minutes and interact in the browser (scroll). That sends a ping, because the browser clock must also be advanced past 60 s.
2. Repeat once more (another 20 minutes).
3. As `admin`, open `/admin`. **Expect** `Used the app 3 or more times` = 1 (alice has 3 visits).

## SE-20: Default day follows the browser clock

1. Fix the browser clock at `2026-11-12T20:00:00Z` (Thu). Sign in. **Expect** `Thu 12` active.
2. Fix it at `2026-12-01T12:00:00Z` (after the conference). Reload. **Expect** `Sun 8` active.
3. Set the browser's time zone to `Asia/Tokyo` with the clock at `2026-11-10T17:00:00Z`. **Expect** `Tue 10` (the conference time zone decides) and card times unchanged (`09:00–09:31` for the opening keynote).

## SE-21: Security behaviour from the browser's point of view

1. From a page served on a different local origin, have a script `fetch` `PUT /api/selections/1302801` with `credentials: 'include'` against the app. **Expect** the request rejected (403 or blocked by the browser), and alice's marks unchanged.
2. Fetch `/`, `/api/me`, `/export/x` and `/healthz`. **Expect** the security headers of spec §11.2 on each.
3. Try to frame the app in an `<iframe>` from another origin. **Expect** it refused.
4. With FEED-SERVER serving a session titled `<img src=x onerror=window.__pwned=1>`, refresh and search for it. **Expect** the title visible as literal text and `window.__pwned` undefined.

## SE-22: Dark mode and desktop smoke

1. With `prefers-color-scheme: dark`, sign in. **Expect** the page background `#0f1115` and cards `#1a1d23` (computed styles), and the favorite card background `#3a2a17`.
2. With a 1280×900 viewport, **expect** the same structure stretched to full width and the grid usable. Compare loosely with screenshots `17` and `18`.

## SE-23: Scheduled refresh in the running system

1. Seed the store, change FEED-SERVER (add a session at Tue 10:30), and invoke the scheduled refresh through the documented manual trigger (HANDOFF.md).
2. In the signed-in browser, reload. **Expect** the new session listed, and `Last updated` showing the refresh time.

## SE-24: Lazy first load failure

1. Empty store, with FEED-SERVER `main` returning 500. Sign in. **Expect** the count line `Could not load the schedule: Feed "main" failed: HTTP 500`, the app frame still usable (tabs, sign out), and no crash.
2. Fix the feed and reload. **Expect** `193 sessions`.

## SE-25: Visual comparison checkpoint

For each of screenshots `01`, `02`, `03`, `07`, `10`, `11`, `13` and `21`, reproduce the same state (same browser clock, same marks, same viewport: iPhone 13 emulation) and capture a screenshot. Store the captures as test artifacts. A human or the evaluator compares them with the references. The automated pass criterion is only that every element named in ui-spec for that screen is present and visible.
