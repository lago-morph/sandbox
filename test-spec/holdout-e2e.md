# Conference Planner: Holdout Acceptance Scenarios (evaluator only)

> **Do not give this file to the implementing agent.** It is the holdout set. The builder sees `spec.md`, `ui-spec.md`, `integration-tests.md`, `synthetic-e2e.md`, `testdata/` and `screenshots/`. The scenarios here deliberately use different sessions, search terms, accounts and paths from the builder-visible scenarios, so that passing them shows the behaviour was implemented, not tuned to known tests.

The evaluator (a separate agent or a person) runs these scenarios against the builder's **deployed** application, with **real** network connections (live Sessionize, a real browser, the real store) and the production configuration. All scenarios are described in words. Automate them with any browser-automation tool, or run them by hand.

---

## Part A: Setup and handoff

### A.1 What the evaluator provides

1. **A deployment target** matching the builder's `HANDOFF.md` (cloud account, local machine and so on).
2. **Usernames.** Pick a fresh random suffix per run (for example `k7q`) so runs don't collide:
   - **U1** = `he-u1-<suffix>` (an ordinary attendee);
   - **U2** = `he-u2-<suffix>` (a second attendee, for isolation tests);
   - **ADM** = `he-adm-<suffix>` (listed in `PLANNER_ADMIN_USERS`);
   - **U3** = `he-u3-<suffix>` (created late, for the notice scenario).
3. **No secrets.** The application generates and stores its own token signing key (spec §12.3). The evaluator neither creates nor needs it: sessions come from signing in, and download links from the download button.
4. **Two feed modes:**
   - **Live mode:** `PLANNER_FEED_BASE_URL` unset (the real Sessionize API).
   - **Frozen mode:** host `testdata/feeds/` at a public HTTPS location as `<base>/<code>/view/All` (for example a static bucket or a static site). Point `PLANNER_FEED_BASE_URL` at `<base>`, and verify the hosted file checksums against `testdata/manifest.json`. Most scenarios use frozen mode because it gives exact numbers.
5. `PLANNER_ENABLE_TEST_HOOKS` **unset (false)**. The production configuration is under test, and the server uses the real time.

### A.2 Signing in during automation

Sign-in is a username form (spec §6.8), so it can be fully automated: type the username, press `Continue`, and press `Create “…”` the first time. Saved browser storage state may be reused across scenarios (the session cookie lasts 7 days). HE-02 MUST go through the full UI flow.

### A.3 Pre-flight checks (fail fast)

| ID | Check |
|---|---|
| PF-1 | `GET /healthz` → 200 `{"status":"ok"}` over HTTPS. |
| PF-2 | The builder's repository contains `HANDOFF.md` and `.env.example` listing every variable of spec §12.1, with no signing key or other secret committed, and no hard-coded or default signing key in code or config (search the repository and its history for key-like literals and for `PLANNER_TOKEN_SECRET` assignments). |
| PF-3 | **First deploy generates the key:** on a deployment whose secret store has no `PLANNER_TOKEN_SECRET`, the app starts and works, and afterwards the key exists in the store (check that it is present, using the means HANDOFF documents; don't read the value out). Sign in as U1, redeploy or restart, reload: U1 is **still signed in** (the key persisted). |
| PF-4 | `HANDOFF.md`'s "reset the store" procedure works: after a reset, `GET /api/sessions` performs a lazy import. |

### A.4 Conventions

- The browser runs as a mobile emulation (iPhone 13) unless stated.
- The **browser clock** may be fixed (it affects only the client's default day and the displayed formatting). The **server clock** is real.
- "Fresh store" means reset per A.3 PF-4.
- Record evidence per scenario: screenshots, HTTP transcripts (with cookies and tokens redacted), and timings.

---

## Part B: Scenarios

### HE-01: Unauthenticated surface
1. With no cookies, `GET /`. **Expect** 200 and the sign-in screen: the heading `KubeCon + CloudNativeCon NA 2026`, the tagline `Salt Lake City, 8 to 12 November.`, the `Username` field, the help text that says no password is needed, and `Continue`.
2. `GET /api/me`, `/api/sessions` and `/api/selections`, and `POST /api/import` → each 401 `{"error":"unauthorized"}`.
3. `GET /api/sessions/1269558` → 401 (detail is not public).
4. Every response above carries `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`, and a CSP whose `script-src` is `'self'` without `unsafe-inline`, and which includes `frame-ancestors 'none'`.

### HE-02: Username sign-in round trip (frozen mode, fresh store)
1. Type U1 with a **typo** (swap two letters) and press `Continue`. **Expect** `There's no user called “<typo>” yet.`, `Create it, or go back if that was a typo?`, and the buttons `Create “<typo>”` and `Back`.
2. Press `Back`. **Expect** the typo still in the field, focused. Correct it to U1 **in upper case** and press Enter. **Expect** the Create step showing U1 in **lower case**. Press `Create “…”`.
3. **Expect** the app, with U1 (lower case) in the header.
4. Inspect cookies. **Expect** the session cookie to be HttpOnly, Secure and SameSite=Lax, with an expiry about 7 days ahead.
5. `GET /api/me` → `{"userId":"<U1>","username":"<U1>"}`.
6. **Expect** the schedule loaded: with the browser clock fixed at `2026-11-11T18:00:00Z`, `Wed 11` is active and shows `207 sessions`.
7. As ADM (through `/admin`, after HE-17's sign-in), **expect** `Registered users` to count U1 but not the typo, which was never created.

### HE-03: Sign-in edge cases
1. Sign out, then sign in as `  ` + U1 + `  ` (surrounding spaces). **Expect** to go straight into the app (no Create step), with U1's state.
2. Try `he u1` (inner space), `x` (too short), a 40-character name, `-abc` and `ünïcode` → each shows the inline error `Use 2–32 letters, digits, dots, dashes or underscores, starting with a letter or digit.` and creates nothing.
3. With `curl`: `POST /auth/signin` with a valid JSON body but no `Origin` → 403. With `Origin: https://evil.example` → 403. With the correct Origin and an unknown name → 200 `{"status":"unknown",…}` and **no** `Set-Cookie`.
4. Open `/?next=https://example.org/` and sign in → you stay on the app, never on example.org.
5. Race: in two browser profiles, reach the Create step for the same new name, then press Create in both within a second. **Expect** both to end up signed in as the same single user.

### HE-04: Two devices, one username
Sign in as U1 on a phone emulation and on a desktop profile. Mark a session on one. **Expect** the mark on the other after a reload. Sign in as `HE-U1-<suffix>` (different case) on a third profile. **Expect** the same marks.

### HE-05: Day totals and ordering on frozen data
As U1, check each day's count: Sun 44, Mon 292, Tue 193, Wed 207, Thu 121. With `All days` on, `857 sessions`. **Expect** the first card on Thu 12 to be the earliest Thursday session, and every card's times to be identical to the corresponding `startsAt` and `endsAt` substrings in `sessions.normalized.json` (spot-check 10 random sessions per day).

### HE-06: Search and filters (holdout terms)
As U1 with `All days`:
1. Search `cilium` → the count equals the number of golden sessions whose title or speakerText contains "cilium" (case-insensitive). Compute it from `sessions.normalized.json` at test time.
2. Search a speaker's **company** that appears only in speakerText (pick one from the golden data at test time) → the matching sessions are listed.
3. Search a word that appears only in a **description** (pick one at test time) → **0** (descriptions are not searched).
4. Clear the search and choose event `ArgoCon` → only sessions whose events include ArgoCon, and every card's where-line ends with `ArgoCon` or a list containing it.
5. Untick All days and go to Sun 8. Choose track `Maintainer Summit` → `40 sessions`.

### HE-07: Tracks sheet on Thursday
1. As U1 on Thu 12, open `Tracks`. **Expect** 28 rows in the golden `tracksSheetOrder`, and counts equal to `perDayPerTrack["2026-11-12"]` (0 for absent tracks, dimmed).
2. Tick `Keynote Sessions` and `📚 Tutorials`. **Expect** the list to show only those tracks on Thursday, the button `Tracks (2)`, and an unchanged visual anchor (the card that was at mid-screen keeps its position within one card height).
3. Switch to Sun 8. **Expect** 44 sessions (the filter is not applied) and no Tracks button. Switch to Tue 10. **Expect** only Keynote Sessions and Tutorials sessions.
4. Close the browser completely, reopen, and sign in from the saved state. **Expect** `Tracks (2)` remembered on this device.
5. Sign in as U1 in a **different browser profile**. **Expect** `Tracks` with nothing selected (the filter is per device, not per user).

### HE-08: Marking, cross-device sync and isolation
1. As U1 (device 1), favorite the Thursday sessions `Closing Remarks` (or any keynote) plus two overlapping Thursday breakout sessions of your choice, and mark one Wednesday session interested.
2. As U1 on device 2 (a separate browser profile), **expect** the same marks and the badge `3★ 1✓`.
3. On device 2, change the Wednesday interested mark to favorite. Reload device 1. **Expect** `4★`.
4. As U2, **expect** no marks. Favorite one session. Reload U1. **Expect** U1 unaffected. Reload U2. **Expect** U2 sees only their own.
5. `GET /api/selections` as U1 and as U2 directly (with each one's cookie) → disjoint lists matching the UI.

### HE-09: My schedule conflicts (holdout data)
1. As U1, on Thu 12, open My schedule with the marks from HE-08. **Expect** the two overlapping breakouts to be side by side, each half-width, both conflict-styled. The keynote has no conflict styling unless it overlaps.
2. Compute the expected columns with the algorithm of spec §9.6 by hand (or with a reference script) and compare them with the blocks' `data-col` and `data-cols`.
3. Favorite the cross-midnight session `1340051` (Wed 19:00–24:00). On Wed 11, **expect** its block to run to the bottom of a grid that extends to `00:00`/`24:00` (the last hour line is `24:00`), and the grid to start at `08:00` or earlier.

### HE-10: Optimistic rollback under real network failure
As U1 in the browser, switch the browser to offline mode and tap a favorite toggle. **Expect** the toggle to flip, then revert, and the toast `Could not save. Check your connection and try again.` Go back online and tap again. **Expect** it to persist (verify by reloading).

### HE-11: Detail sheet with real links
1. As U1, open session `1233585`. **Expect** `When` `Tue 10, 11:30–12:00 (Salt Lake City)`, a `⬇ Slides` link (https, new tab, `rel` includes `noopener` and `noreferrer`), the description as plain text with its line breaks, and a Speakers list.
2. Open a session without slides or speakers (for example a `Breaks` session). **Expect** no links row, no Speakers heading, and the `Room` row present.
3. Open a maintainer session (Sun 8). **Expect** `Event` `CNCF Maintainer Summit` and a `Format` row if it has a category.

### HE-12: Refresh against the **live** Sessionize API
1. Switch the deployment to live mode (unset `PLANNER_FEED_BASE_URL`, redeploy or restart per HANDOFF), keeping the store.
2. As U1, tap `Refresh schedule`. **Expect** within 30 s a toast `Updated: <a> added, <u> changed, <r> removed (<t> total)` whose numbers are consistent: `t` equals the new `All days` count, and `a - r` equals the change from the previous total. `Last updated` shows the current conference-time weekday and minute.
3. **Expect** all of U1's marks still present, and those whose sessions still exist still shown.
4. Note: live data may differ from the frozen snapshot. Exact numbers are not asserted in this scenario.

### HE-13: Feed outage behaviour
1. In frozen mode, make one hosted feed file unavailable (rename it so it returns 404). As U1, tap Refresh. **Expect** the toast `Refresh failed: Feed "<kind>" failed: HTTP 404` and the schedule unchanged.
2. Reset the store (PF-4) while the feed is still missing. Reload as U1. **Expect** `Could not load the schedule: Feed "<kind>" failed: HTTP 404` and a usable frame.
3. Restore the file and reload. **Expect** the full schedule and U1's marks still present (the reset clears sessions, not selections). Expect selections to survive if HANDOFF's reset is sessions-only. If the reset wipes everything, record that and re-mark.

### HE-14: Marks survive schedule removal (frozen mode, editable host)
1. U1 favorites `1205589`. Upload a modified `main.json` without session `1205589` and refresh. **Expect** `1 removed`, the card gone, and the badge decremented.
2. U1 creates a download link and downloads it. **Expect** `1205589` in `notFoundInFeeds`.
3. Restore the original `main.json` and refresh. **Expect** `1 added` and `1205589` favorite again.

### HE-15: Download link end to end (real time)
1. U1 opens the download sheet. **Expect** an `https://<origin>/export/…` URL, and the expiry line `Valid for 5 minutes, until HH:MM Salt Lake City time.`, where HH:MM is the current conference time plus 5 minutes.
2. `Copy link`. **Expect** the toast `Link copied` and the clipboard holding the URL.
3. Download it with `curl` (no cookies). **Expect** 200, the attachment filename `kubecon-na-2026-my-sessions-<today UTC date>.json`, valid JSON, `counts` matching U1's marks, raw Sessionize session objects, `sources` listing four URLs, and sessions sorted by `startsAt`.
4. Wait **5 minutes and 10 seconds** and download again. **Expect** 410 with `This download link is invalid or has expired. Create a new one in the planner.`
5. Replace the token in the URL with U1's session cookie value → 410. Truncate the token → 410. Append `/x` → 404.
6. U2's download link contains only U2's sessions.

### HE-16: "What's new" notice (real time)
1. Configure `PLANNER_NOTICES` with one notice whose `since` is **now + 10 minutes**, with id `he-notice`, title `What's new`, and text `Holdout notice text.` (Redeploy if required.)
2. Ensure U1 has used the app before (from the earlier scenarios). After `since` has passed, U1 opens the app. **Expect** the notice card with that text and `Got it`.
3. Reload. **Expect** no notice. Open on device 2. **Expect** no notice.
4. U3, created **after** `since`, **does not** see it.
5. Reconfigure with `until` in the past. Nobody sees it.

### HE-17: Admin and usage statistics
1. Open `/admin` with no cookie. **Expect** `Sign in required` and a `Sign in` button. Press it and sign in as ADM (create it). **Expect** to land on `/admin` with `Usage`, `Registered users` and `Used the app 3 or more times`.
2. **Expect** `Registered users` ≥ the number of usernames created so far (U1, U2, ADM, …), and the `As of` time equal to the current conference time (±1 min).
3. As U1, `/admin` → 403 `Admin access required`.
4. **Visit counting (long-running, optional tier):** with a fresh username, use the app, wait 16 minutes and use it again (scroll), then wait 16 minutes and use it again. **Expect** `Used the app 3 or more times` to increase by 1. Uses less than 15 minutes apart do not count.

### HE-18: CSRF and cross-origin protection on the deployment
1. From a page on a different HTTPS origin (any static host), run `fetch('<origin>/api/selections/1302801', {method:'PUT', credentials:'include', body:'{"status":"favorite"}'})` while U1 is signed in to the app in the same browser. **Expect** that the mark is not created (verify through U1's UI).
2. With U1's cookie, use `curl` to send `PUT /api/selections/1302801` with `Origin: https://evil.example` → 403. With the correct `Origin` → 204.
3. Embedding the app in an iframe on another origin is refused.

### HE-19: Robustness probes
With U1's cookie and the correct Origin:
- `PUT /api/selections/1302801` with `{"status":"maybe"}` → 400 `status must be favorite or interested`;
- with the body `nope` → 400 `invalid JSON body`;
- with a 200 KB body → 413;
- `PUT /api/selections/does-not-exist` → 404 `unknown session`;
- `GET /api/sessions/%E0%A4%A` → 404;
- `GET /api/nothing` → 404 JSON;
- `POST /api/notices/whatever/seen` → 404;
- `DELETE /api/selections/1302801` twice → 204, 204.

None of these returns a 5xx.

### HE-20: Session lifetime and sign-out
1. U1 signs out. **Expect** the sign-in screen and the browser cookie removed. Replaying the old cookie value with `curl` may still work until it expires (sessions are stateless tokens); record the behaviour.
2. Edit the cookie value in the browser (change one character). **Expect** the sign-in screen on reload.

### HE-21: Secret rotation
Rotate the key per HANDOFF (delete it from the secret store and restart or redeploy; a new one is generated). **Expect** every signed-in browser to show the sign-in screen on its next action, outstanding download links to return 410, and marks to be preserved after signing in again.

### HE-22: Scheduled refresh
Using HANDOFF's manual trigger for the scheduled job (or by waiting for its schedule, if feasible), with a modified hosted feed that adds one Tuesday session, **expect** the session to appear for U1 after a reload and `Last updated` to change. Configure a window that excludes today and trigger again. **Expect** no change (verify through `Last updated`).

### HE-23: Performance and payload
1. On a throttled "Fast 3G" network profile, a cold load (signed in, frozen data, store already imported) shows the first cards within 5 s.
2. The `GET /api/sessions` payload is < 400 KB uncompressed, and the response is compressed in transit if the platform supports it (record whether it is).
3. Typing in search with `All days` on updates the list in < 100 ms per keystroke on a mid-range emulated CPU (4× slowdown), measured with the browser's performance tools.

### HE-24: Accessibility audit
Run an automated accessibility checker (for example axe) on Browse, My schedule, the detail sheet, the Tracks sheet, the download sheet, and the sign-in screen in both states (form and Create/Back), including its error state. **Expect** no "critical" violations. Spot-check that the toggles expose `aria-pressed`, the sheets are dialogs with accessible names, and every icon-only button has a name (`Download my sessions`, `Copy link`, `Close`).

### HE-25: Visual fidelity review
Reproduce the states of screenshots `01, 01b, 01c, 02, 03, 06, 07, 09, 10, 11, 12, 13, 17, 19, 20, 21, 23` on the deployment (same viewport and browser clock; marks set as in the reference). Compare them side by side with the references. Pass if a reviewer judges each one "same design": same structure, order, copy, colours and states, and similar proportions. Pixel equality is not required. Record the differences found.

### HE-26: Content safety with hostile data (frozen-mode host)
Upload a modified `main.json` in which one session has the title `<script>alert(1)</script>`, a description containing `<img src=x onerror=alert(2)>`, a Presentation Slides answer `javascript:alert(3)`, and a speaker company `"><b>x</b>`. Refresh. **Expect** all of it shown as literal text, no script execution, and no Slides link for that session. Restore the file.

### HE-27: Time zone independence
Run the browser with its time zone set to `Pacific/Auckland` and then `America/New_York`. **Expect** identical card times, detail `When` rows and grid positions in both (everything is in conference wall-clock time). `Last updated` and the export expiry are shown in conference time.

### HE-28: Mobile ergonomics
On a 320 px wide viewport: no horizontal scrolling on Browse, My schedule or any sheet. All toggles, tabs, the FAB and close buttons are ≥ 44×44 px (measure the bounding boxes). The FAB does not cover the last card when scrolled to the bottom.

---

## Part C: Reporting

For each PF and HE item, record `PASS`, `FAIL` (with evidence) or `BLOCKED` (with the reason, for example a platform limitation). A run passes acceptance when:
- all PF checks pass;
- HE-01 to HE-11, HE-13 to HE-16, HE-17 steps 1–3, HE-18, HE-19, HE-21, HE-26 and HE-27 pass;
- the remaining items pass, or are BLOCKED with a reason that is not an implementation defect.
