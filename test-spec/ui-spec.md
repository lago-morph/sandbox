# Conference Planner — UI Specification

Companion to `spec.md`. This document is **normative** for layout, visual language, copy, interaction, accessibility names and test hooks. Section references such as §9.3 point to `spec.md`.

**How to read the screenshots.** `screenshots/` holds reference captures of the original application, taken on an emulated iPhone 13 (390×844 CSS px, device scale factor 3) unless the name says `desktop`. The browser clock was fixed at Tue 10 Nov 2026 10:00 conference time. They show what "look similar" means. Where a screenshot and this text disagree, **the text wins**. Known differences:
- Sign-in buttons: the screenshots show two providers (`Google`, `Cloudflare`). A clone shows one button per configured provider.
- `24-admin-forbidden.png` shows the original provider-specific wording. The new wording is in §U12.
- The original header also had a bell button for email summaries. That feature is out of scope, and the bell was hidden in the captures.
- "Last updated" times and export link times in the captures reflect when they were taken.

**Fidelity target.** Same information architecture, same copy, same controls, same colours and states, and closely similar proportions. Pixel-perfect equality is **not** required. Fonts are the platform system UI font.

---

## U1. Visual language

### Colour tokens

| Token | Light | Dark (`prefers-color-scheme: dark`) | Used for |
|---|---|---|---|
| `--bg` | `#f6f7f9` | `#0f1115` | Page background, sticky nav |
| `--fg` | `#111827` | `#e5e7eb` | Text |
| `--muted` | `#6b7280` | `#9ca3af` | Secondary text, times, counts |
| `--card` | `#ffffff` | `#1a1d23` | Cards, sheets, inputs |
| `--line` | `#e5e7eb` | `#2d323b` | Borders, separators, grid hour lines |
| `--accent` | `#f38020` | same | Primary buttons, active tab underline, favorite toggle, active FAB, notice border |
| `--accent-fg` | `#ffffff` | same | Text on accent |
| `--sel` | `#fff4e8` | `#3a2a17` | Favorite card background (with an `--accent` border) |
| `--int` | `#ecfdf5` | `#0f2e25` | Interested card background |
| `--int-line` | `#059669` | `#10b981` | Interested border, interested toggle fill, slides dot |
| `--block` | `#dbeafe` | `#1e3a5f` | Grid block background |
| `--block-line` | `#3b82f6` | `#60a5fa` | Grid block left border, Browse duration bar |
| `--conflict` | `#dc2626` | same | Conflicting grid block border |
| Header | bg `#1f2937`, text `#ffffff`, link `#fbbf24` | same | Top bar |
| Toast | bg `#111827`, text `#ffffff` | same | Toast |

### Typography and shape

- Font: system UI stack (`system-ui, -apple-system, Segoe UI, Roboto, sans-serif`), base 15 px, line-height 1.4.
- Times use tabular numerals.
- Small and secondary text: 13 px. Grid text: 12 px (hour labels 11 px). Sheet titles: 19 px. Large buttons: 17 px.
- Radii: buttons and inputs 8 px; cards 10 px; grid blocks 6 px; sheets 14 px (top corners only); round toggles 50%; FAB 22 px.
- Minimum heights: buttons and inputs 40 px; tabs, toggles, track rows, close buttons and the FAB 44 px.

---

## U2. Page frame (signed in)

Screenshots: `02`, `03`, `11`, `17`.

1. **Top bar** (not sticky): dark header, 8 px × 12 px padding.
   - Left: brand `KubeCon NA 2026 planner`, semibold.
   - Right, in order:
     - a download icon button (box with an up arrow; accessible name `Download my sessions`; tooltip the same);
     - the user's email, ellipsized, at most 45% of viewport width; `Signed in` if the email is empty;
     - the link `Sign out` (amber `#fbbf24`) → `/auth/logout`.
2. **Sticky navigation** (sticks to the top on scroll; `--bg` background; bottom border):
   - **View tabs:** two equal-width buttons, `Browse` and `My schedule <badge>` (badge per §9.5, for example `My schedule 6★ 3✓`). The active tab is semibold with a 3 px `--accent` bottom border.
   - **Day tabs:** five equal-width buttons with the profile day labels (`Sun 8` … `Thu 12`), 14 px, styled like the view tabs when active.
3. **Content:** the Browse section or the My schedule section.
4. **Footer** (muted, 13 px):
   - line 1: `Times: Salt Lake City (MST)`;
   - line 2: the button `Refresh schedule` followed by `Last updated <Wkd> <HH:MM>`. That text is `lastImportAt` formatted in the conference time zone as a short weekday plus 24-hour time, for example `Last updated Fri 20:26`. It is empty if `lastImportAt` is null.

While Booting (§9.1), only the brand is visible.

---

## U3. Sign-in screen

Screenshot: `01-sign-in.png`.

Centered column, max width 480 px, about 15% from the top:
- top bar with only the brand;
- heading (h1) `KubeCon + CloudNativeCon NA 2026`;
- paragraph `Salt Lake City, 8 to 12 November.`;
- a vertical stack (max width 320 px, 12 px gap) of large primary (accent) buttons, one per configured provider in `PLANNER_PROVIDERS` order: `Sign in with <DisplayName>`, each linking to `/auth/<id>/login`.

---

## U4. Browse: controls

Screenshots: `02`, `04`, `06`.

A two-column grid below the sticky nav (12 px side padding):
- Row 1: a search input (placeholder `Search title, speaker, company`, type search, no autocomplete) filling the width, then the checkbox `All days` on the right.
- Row 2: the select `All tracks` + the track options (full width). **Hidden on track days** (Tue–Thu), where the Tracks FAB replaces it.
- Row 3: the select `All co-located events` + the event options (full width).
- Then the **count line** (muted 13 px): `<n> sessions`, `1 session`, `Loading schedule…` while loading, or `Could not load the schedule: <error>`.

Every control applies on input immediately (no submit button).

---

## U5. Session card (Browse list item)

Screenshots: `02`, `03`.

A rounded card (`--card`, 1 px `--line` border, 10 px radius, 6 px vertical gap between cards):

- **Duration bar:** a 4 px `--block-line` bar along the top edge, from the left, `durationBarPercent`% wide (60 min or more = full width). Omitted when the percentage is 0.
- **Body** (tapping it opens the detail sheet):
  1. **Time line** (muted, 13 px, tabular): `HH:MM–HH:MM` (en dash). When `All days` is on, it is prefixed by the day label and a space: `Tue 10 11:30–12:00`. If `hasSlides`, a 7 px `--int-line` dot follows, with accessible name `Slides available`.
  2. **Title** (semibold; wraps anywhere).
  3. **Where line** (muted): the *last* `|`-separated, trimmed, non-empty segment of `room`, then ` · `, then the events joined by `, ` (or the `track` if there are no events). If the room is empty, only the second part shows. Example: room `Salt Palace | Level 1 | Grand Ballroom H` and track `AI Inference + Agentic` gives `Grand Ballroom H · AI Inference + Agentic`.
  4. **Speaker line** (muted): `speakerText`, only if non-empty.
- **Mark toggles** (right column, vertically centered, 6 px gap): two 44 px round buttons.
  - Favorite: glyph `☆` when off, `★` when on. When on it has an `--accent` fill and white glyph. Accessible name `Favorite: plan to attend` when off, `Remove favorite` when on. `aria-pressed` reflects the state.
  - Interested: a check-mark icon (drawn as an SVG so it is optically centered). When on it has an `--int-line` fill and white icon. Accessible name `Interested: watch the recording later` when off, `Remove interested` when on. `aria-pressed` reflects the state.
- **Card state styling:** favorite → background `--sel`, border `--accent`. Interested → background `--int`, border `--int-line`.
- **Empty and overflow rows:** a centered muted row reading `No sessions match.`, or, after 400 cards, `Showing the first 400. Narrow the search to see more.`
- The list has bottom padding (about 72 px), so the FAB never covers the last card.

---

## U6. Browse: list behaviour

- Ordering, filtering and counts follow §9.3.
- Scroll memory per day and the All-days key follows §9.5.
- Marks change instantly (§9.2). On failure, the card reverts and a toast appears (`16-save-failed-toast.png`).
- Search screenshots: `04-browse-search-all-days.png` (`opentelemetry` + All days → 25 sessions, each prefixed with a day label) and `05-browse-no-match.png`.

---

## U7. Tracks FAB and Tracks sheet

Screenshots: `03` (FAB at the bottom left), `07`, `08`, `09`.

**FAB:** fixed at the bottom left (16 px from the left; 20 px plus the safe-area inset from the bottom), a pill (44 px tall, 22 px radius), semibold, with a card background and shadow. Label `Tracks` or `Tracks (<n>)`. With n > 0 it has an accent fill and white text. It is visible only in Browse on track days (§9.4).

**Sheet** (dialog, `aria-modal`, labelled by its title):
- Backdrop: 25% black. The sheet is anchored to the bottom, at most 640 px wide and 70% of viewport height, and scrolls inside.
- A close button `✕` at the top right (44 px, accessible name `Close`).
- Title (h2) `Tracks`.
- Help text (muted): `Filters Browse for Tue–Thu. Nothing selected shows all tracks. Counts are for the selected day.`
- One row per track (44 px min; separator line): a checkbox (22 px), the track name (flex), and the count for the selected day (muted, right). Rows with a count of 0 are at 55% opacity.
- Actions, right-aligned: `Show all tracks` (secondary) and `Done` (primary).
- Interactions: each checkbox change applies immediately to the list behind the sheet, with anchoring (§9.4). `Show all tracks` clears all checkboxes and applies. `Done`, `✕`, a backdrop tap or Escape closes the sheet.

---

## U8. Session detail sheet

Screenshot: `10-detail-sheet-interested-with-slides.png`.

Bottom sheet (dialog): 45% black backdrop, max width 640 px, max height 92% of viewport, scrolls inside, 16 px padding, close button `✕` (`Close`) at the top right.

Content, top to bottom:
1. **h2:** the title.
2. **Definition list** (two columns, label muted, 14 px):
   - `When` → `<day label>, HH:MM–HH:MM (Salt Lake City)`, for example `Tue 10, 14:50–15:20 (Salt Lake City)`
   - `Room` → the full room string, or `TBA` if empty
   - `Track` → the track
   - `Event` or `Events` (plural when there is more than one) → the events joined by `, `. Only shown if there are events.
   - `Format` → the format. Only shown if non-null.
3. **Mark buttons** (8 px gap, wrap):
   - `☆ Favorite`, which reads `★ Favorite` and uses the primary style when favorite;
   - `✓ Interested`, which uses the primary style when interested.
   - Both expose `aria-pressed`. Tapping them follows §9.2.
4. While loading: the muted text `Loading…`.
5. After loading:
   - **Links row** (only if any): `⬇ Slides` (if `slidesUrl`), then `▶ Recording` (if `recordingUrl`). Secondary buttons; open in a new tab.
   - **Description:** plain text, line breaks preserved, wraps anywhere.
   - **Speakers** (if any): h3 `Speakers`, then a list. Each item has the name in bold and, if there is a title or company, a line break and muted `<title>, <company>` (empty parts omitted).
6. On a load error, the muted text `Could not load details.` replaces `Loading…`.

---

## U9. My schedule

Screenshots: `11-my-schedule-conflicts.png`, `12-my-schedule-empty-day.png`, `18-desktop-my-schedule.png`, `20-dark-my-schedule.png`.

- Shows **favorites only** for the selected day (interested sessions are not shown here).
- **Empty day:** a centered muted paragraph `No favorites for this day yet. Tap ☆ in Browse to plan what to attend.`
- **Grid:** a 46 px left gutter holds the hour labels (`HH:00`, 11 px muted, sitting on top of their line). Hour lines are 1 px `--line`. The geometry follows §9.6.
- **Block:**
  - `--block` background, 3 px left border `--block-line`, 6 px radius, 2 px right gap, 12 px text.
  - Content: line 1 is `HH:MM` plus the slides dot if available; line 2 is the semibold title, clamped to 3 lines.
  - **Short** blocks (height < 40 px) show time, dot and title on one line, with the title ellipsized.
  - **Conflict** blocks: the left border and a 1 px inset outline use `--conflict`.
  - Tapping a block opens the detail sheet.
- The Tracks filter and the search do **not** affect My schedule.

---

## U10. Download-link sheet

Screenshots: `13-download-link-sheet.png`, `14-download-link-copied-toast.png`, `25-download-link-expired.png` (the JSON error that an expired or invalid link returns).

Bottom sheet (dialog) opened by the header download button:
- `✕` (`Close`).
- h2 `Download my sessions`.
- Muted text: `A JSON file of your ★ favorite and ✓ interested sessions with everything Sessionize publishes about them, fetched fresh when the link is opened. Anyone with the link can download it until it expires.`
- A row containing a read-only text input (accessible name `Download link`) and a 44 px copy icon button (accessible name `Copy link`).
- Muted expiry line: `Valid for 5 minutes, until HH:MM Salt Lake City time.`, or the error copy.
- Close: `✕` or a backdrop tap.

---

## U11. "What's new" notice

Screenshot: `21-whats-new-notice.png`.

A floating card (not modal), fixed 64 px from the top with 12 px side margins, max width 520 px, centered. It has a `--card` background, a 2 px `--accent` border, 12 px radius and a shadow. Content: the bold title, one paragraph per notice text, and a right-aligned primary button `Got it` that hides the card. Role: `status` (polite live region).

---

## U12. Admin pages

Screenshot: `23-admin-usage-page.png` (the usage page). These pages are server-rendered, with the same stylesheet and centered column.

- **Usage (admin):** h1 `Usage`. A two-column stats list: `Registered users` → `<n>` and `Used the app 3 or more times` → `<n>` (numbers bold, 24 px, right-aligned). Then the muted text `A user is registered once they have signed in. A new use is counted when they are active more than 15 minutes after their previous activity. As of <Wkd HH:MM> Salt Lake City time.` Then the button `Back to the planner` → `/`. Page `<title>`: `KubeCon planner admin`.
- **Sign-in required** (not signed in): h1 `Sign in required`, text `Sign in to see usage statistics.`, then one primary button per provider `Sign in with <DisplayName>` → `/auth/<id>/login?next=/admin`.
- **Forbidden** (signed in, not an admin; HTTP 403): h1 `Admin access required`, text `The usage page is only available to the planner's administrators.`, button `Back to the planner` → `/`.

## U13. Sign-in problem page

Screenshot: `22-sign-in-error-page.png`. Spec §8.4.

---

## U14. Copy catalogue (all user-visible strings)

| Where | String |
|---|---|
| Brand | `KubeCon NA 2026 planner` |
| Document title | `KubeCon Planner` |
| Sign-in | `KubeCon + CloudNativeCon NA 2026` · `Salt Lake City, 8 to 12 November.` · `Sign in with <Display>` |
| Header | `Download my sessions` (accessible name) · `Signed in` (no email) · `Sign out` |
| View tabs | `Browse` · `My schedule` + badge |
| Controls | `Search title, speaker, company` · `All days` · `All tracks` · `All co-located events` |
| Count line | `<n> sessions` · `1 session` · `Loading schedule…` · `Could not load the schedule: <err>` |
| List | `No sessions match.` · `Showing the first 400. Narrow the search to see more.` |
| Toggles | `Favorite: plan to attend` · `Remove favorite` · `Interested: watch the recording later` · `Remove interested` · `Slides available` |
| Tracks | `Tracks` · `Tracks (<n>)` · `Filters Browse for Tue–Thu. Nothing selected shows all tracks. Counts are for the selected day.` · `Show all tracks` · `Done` |
| Detail | `When` · `Room` · `Track` · `Event` · `Events` · `Format` · `TBA` · `(Salt Lake City)` · `☆ Favorite` · `★ Favorite` · `✓ Interested` · `Loading…` · `⬇ Slides` · `▶ Recording` · `Speakers` · `Could not load details.` |
| My schedule | `No favorites for this day yet. Tap ☆ in Browse to plan what to attend.` |
| Footer | `Times: Salt Lake City (MST)` · `Refresh schedule` · `Refreshing…` · `Last updated <Wkd> <HH:MM>` |
| Toasts | `Updated: <a> added, <u> changed, <r> removed (<t> total)` · `Refresh failed: <err>` · `Refresh failed.` · `Could not save. Check your connection and try again.` · `Link copied` |
| Export sheet | `Download my sessions` · (explanation, §U10) · `Creating link…` · `Valid for 5 minutes, until <HH:MM> Salt Lake City time.` · `Could not create a link. Check your connection and try again.` · `Download link` · `Copy link` |
| Notice | `<title>` · `<text>` · `Got it` |
| Close buttons | `✕` with accessible name `Close` |

---

## U15. Accessibility and test hooks

End-to-end tests (synthetic and holdout) locate elements **by role and accessible name first**, and use `data-testid` hooks only where no stable name exists. Both are part of the contract.

### Roles and names (required)

| Element | Role | Accessible name |
|---|---|---|
| View tabs | button (or tab) | `Browse`; `My schedule …` (the name starts with `My schedule`) |
| Day tabs | button (or tab) | `Sun 8`, `Mon 9`, `Tue 10`, `Wed 11`, `Thu 12`. The active one exposes `aria-pressed="true"` or `aria-selected="true"`. |
| Search | searchbox | `Search title, speaker, company` (placeholder or label) |
| All days | checkbox | `All days` |
| Track select | combobox | `All tracks` is the first option; accessible name `Track` |
| Event select | combobox | `All co-located events` is the first option; accessible name `Co-located event` |
| Favorite toggle | button, `aria-pressed` | `Favorite: plan to attend` / `Remove favorite` |
| Interested toggle | button, `aria-pressed` | `Interested: watch the recording later` / `Remove interested` |
| Tracks FAB | button | `Tracks` / `Tracks (n)` |
| Tracks sheet | dialog | `Tracks` |
| Track row | checkbox | the track name |
| Detail sheet | dialog | the session title |
| Detail mark buttons | button, `aria-pressed` | `☆ Favorite` / `★ Favorite`; `✓ Interested` |
| Export sheet | dialog | `Download my sessions` |
| Download button | button | `Download my sessions` |
| Copy | button | `Copy link` |
| Link field | textbox (read-only) | `Download link` |
| Close buttons | button | `Close` |
| Refresh | button | `Refresh schedule` / `Refreshing…` |
| Toast | status (live region) | — |
| Notice | status | — |

### `data-testid` hooks (required)

| Hook | On | Extra attributes |
|---|---|---|
| `session-card` | each Browse card | `data-session-id`, `data-mark` = `none` \| `favorite` \| `interested` |
| `session-open` | the tappable body of a card | — |
| `session-count` | count line | — |
| `grid` | My schedule container | — |
| `grid-block` | each block | `data-session-id`, `data-col`, `data-cols`, `data-conflict` = `true` \| `false` |
| `grid-empty` | the empty-day message | — |
| `my-badge` | the badge inside the My schedule tab | — |
| `last-updated` | the footer "Last updated" text | — |
| `toast` | the toast | — |
| `notice` | the notice card | — |
| `detail-body` | the detail sheet content | — |
| `export-expiry` | the expiry or error line | — |
| `track-count` | the count in each track row | `data-track` |

---

## U16. Screenshot index

| File | Shows |
|---|---|
| `01-sign-in.png` | Sign-in screen |
| `02-browse-default-tuesday.png` | Signed in, default day Tue 10 (browser clock = Tuesday), no marks, Tracks FAB |
| `03-browse-marked-favorite-and-interested.png` | Favorite card (orange) and interested card (green), toggles on, badge `6★ 3✓`, slides dots |
| `04-browse-search-all-days.png` | Search `opentelemetry` with All days: day-prefixed times, count |
| `05-browse-no-match.png` | `No sessions match.` |
| `06-browse-monday-event-filter.png` | Mon 9: track dropdown visible, event `FluxCon` selected |
| `07-tracks-sheet.png` | Tracks sheet over the list; zero-count row dimmed |
| `08-tracks-sheet-two-selected.png` | Security and Observability checked |
| `09-browse-filtered-by-tracks.png` | List filtered; FAB `Tracks (2)` active |
| `10-detail-sheet-interested-with-slides.png` | Detail: When, Room, Track, mark buttons (Interested active), Slides link, description |
| `11-my-schedule-conflicts.png` | Grid, Tue 10: a three-way conflict at 11:30 (red), single blocks, short single-line blocks |
| `12-my-schedule-empty-day.png` | Empty-day message (Thu 12) |
| `13-download-link-sheet.png` | Download link sheet with URL and expiry |
| `14-download-link-copied-toast.png` | `Link copied` toast |
| `15-refresh-result-toast.png` | Footer and the `Updated: …` toast |
| `16-save-failed-toast.png` | Save failure toast after a rollback |
| `17-desktop-browse.png`, `18-desktop-my-schedule.png` | 1280 px desktop |
| `19-dark-browse.png`, `20-dark-my-schedule.png` | Dark mode |
| `21-whats-new-notice.png` | Notice card for a returning user |
| `22-sign-in-error-page.png` | Sign-in problem page (`access_denied`) |
| `23-admin-usage-page.png` | Admin usage page |
| `24-admin-forbidden.png` | Original forbidden page (wording superseded by §U12) |
| `25-download-link-expired.png` | 410 JSON for an invalid or expired download link |
