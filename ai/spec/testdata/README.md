# Test data

These are real conference schedule feeds, frozen on **2026-11-28 03:22 UTC** from the Sessionize public API. They are the oracle data for every parser, merger, importer, layout and end-to-end test in this spec.

```
testdata/
  manifest.json                     capture time, source URLs, byte sizes and SHA-256 of every file
  feeds/
    main.json        (1.99 MB)      https://sessionize.com/api/v2/svi82w6c/view/All
    colocated.json   (0.80 MB)      https://sessionize.com/api/v2/ayajbd6b/view/All
    maintainer.json  (0.12 MB)      https://sessionize.com/api/v2/qtujim6y/view/All
    sponsor.json     (0.03 MB)      https://sessionize.com/api/v2/etvmcsmr/view/All
  expected/
    golden.json                     aggregate expected values (below)
    sessions.normalized.json        all 857 merged sessions in spec §4.2 shape and order
    layout-reference.json           a worked My-schedule layout case (spec §9.6)
```

## Rules

- **Do not edit** the files under `feeds/`. Verify them against `manifest.json` before a test run. A test that needs different data builds it in code (the MINI feeds), or writes a modified copy into a temporary directory.
- **Serve them over HTTP** for integration and end-to-end tests: map `<base>/<code>/view/All` to `feeds/<kind>.json` and point `PLANNER_FEED_BASE_URL` at `<base>`. The application then fetches them exactly as it fetches the live API.
- **The expected files are the oracle.** They were produced by the original application's own parser and merger from these exact feeds. Don't regenerate them from a new implementation. If you believe one is wrong, report it.
- The live API may change or disappear at any time. Tests MUST NOT depend on it.

## Key golden values (`expected/golden.json`)

| Key | Value |
|---|---|
| Raw sessions per feed | main 603, colocated 229, maintainer 40, sponsor 14 |
| Skipped for invalid times | 0 in every feed |
| Repeated ids across feeds | 14 (every sponsor session also appears in main) |
| After de-duplication | 872 |
| Umbrella placeholders removed | 11 (for example `Agentics Day: MCP + Agents Hosted by CNCF - Full Day Event \| ALL ACCESS PASS REQUIRED`) |
| Co-located registration entries removed | 4 |
| **Merged total** | **857** (main 592, colocated 225, maintainer 40) |
| Per day | Sun 8: 44 · Mon 9: 292 · Tue 10: 193 · Wed 11: 207 · Thu 12: 121 |
| Track dropdown options | 31 (`trackDropdownOptions`) |
| Event dropdown options | 12 (`eventDropdownOptions`) |
| Tracks sheet order | 28 (`tracksSheetOrder`) |
| Per-day per-track counts | `perDayPerTrack` |
| Sessions with slides | 301 |
| Sessions with a recording link | 0 (use MINI feeds to test recording links) |
| Link kinds present | Slides 301, Website 23, GitHub 16, Demo 6 |
| Sessions with no speakers | 129 |
| Sessions ending on a later day | `1340051` (Wed 19:00 → Thu 00:00) |
| First / last ids in merged order | `1304040, 1304069, 1318418` / `1289733, 1289734, 1375121` |
| Search (title or speakerText, all days) | `kubernetes` 144 · `ebpf` 12 · `google` 59 · `security` 19 · `opentelemetry` 25 · `zzzz-no-match` 0 |

## Raw feed shape (summary)

Each feed is `{ sessions[], speakers[], questions[], categories[], rooms[] }`.
- **Session:** `id` (string of digits), `title`, `description`, `startsAt`/`endsAt` (local wall-clock), `speakers` (speaker ids), `categoryItems` (item ids), `questionAnswers` (`{questionId, answerValue}`), `roomId`, `liveUrl`, `recordingUrl`, plus fields the planner does not use.
- **Speaker:** `id` (UUID), `firstName`, `lastName`, `fullName`, `tagLine`, `questionAnswers`, plus other fields.
- **Question:** `{id, question}`. The ones that matter are `Company`, `Speaker Title`, `Presentation Slides`, `GitHub Repository`, `Project Demo`, `Website`.
- **Category:** `{title, items: [{id, name}]}`. The ones that matter are `All Sessions` (all feeds), `Session format` (colocated) and `Session Category` (maintainer).
- **Room:** `{id, name}`. Names look like `Salt Palace | Level 1 | Grand Ballroom H`.
