# Spec: `headless-browser-on-sandbox-host`

- **ID**: SKILL-SPEC-2a22fd07e1
- **Source retrospective**: ../2026-11-29-13.md

## Intent

Get a working headless Chromium (Playwright) with correct emoji rendering on an ai-sandbox host that has no browser preinstalled and is missing Chromium's shared libraries, without permanently changing the system except where the owner asks. Agents need it to take reference screenshots and to run browser end-to-end tests.

On 2026-11-28 the generic environment text said "Chromium and a matching Playwright are pre-installed". On this host that was false:
- `require('playwright')` failed with `MODULE_NOT_FOUND`;
- after `npx playwright install chromium`, launching failed with `libnspr4.so: cannot open shared object file`;
- emoji in session titles rendered as empty boxes until `fonts-noto-color-emoji` was installed.

Each of these cost a round trip. One recipe removes all of them.

## Trigger

- **Direct:** "take screenshots", "run it in a browser", "use Playwright", "Playwright isn't working", "screenshots look wrong / boxes instead of emoji".
- **Proactive:** before any task that needs a headless browser on an ai-sandbox host, when `node -e "require('playwright')"` fails or Chromium launch errors mention a missing `.so`.
- **Negative:** don't use when the project pins its own `@playwright/test` and its browsers already launch, or on hosts where the browser works out of the box (check first).

## Inputs

- A scratch directory outside any repository (default `/tmp/browserkit`).
- Network access to npm and the Ubuntu archive.
- Whether the owner allows system-wide font installation (it needs `sudo`).

## Outputs

- `/tmp/browserkit/node_modules/playwright` and a downloaded Chromium headless-shell in `~/.cache/ms-playwright`.
- `/tmp/browserkit/libs/usr/lib/x86_64-linux-gnu/*.so*`: the extracted shared libraries.
- Optionally the system package `fonts-noto-color-emoji`, installed only with the owner's consent.
- A one-line launch prefix that callers use: `LD_LIBRARY_PATH=/tmp/browserkit/libs/usr/lib/x86_64-linux-gnu node <script>`.

## Workflow

1. **Probe:** `node -e "require('playwright')"`. If it succeeds and `chromium.launch()` works in a two-line script, stop: nothing to do.
2. **Install Playwright into the kit:** `mkdir -p /tmp/browserkit && cd /tmp/browserkit && npm init -y && npm i playwright && npx playwright install chromium`. Don't install into a project repository, and don't add it to a project's `package.json`.
3. **Find the missing libraries:** `ldd ~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell | grep "not found"`.
4. **Fetch them without root:**
   - `mkdir -p /tmp/browserkit/debs /tmp/browserkit/libs && cd /tmp/browserkit/debs`
   - `apt-get download libnspr4 libnss3 libasound2t64`, falling back to `libasound2` when `apt-cache show libasound2t64` fails.
   - For each `.deb`: `dpkg-deb -x <deb> /tmp/browserkit/libs`.
5. **Re-check:** run `ldd` again with `LD_LIBRARY_PATH` set. It must print no `not found`. If one still appears, map it to its package with `apt-file`, or with the name pattern `lib<name><soversion>`, and repeat step 4.
6. **Check emoji:** run `fc-list | grep -i emoji`. If there's no output, **ask the owner** before `sudo apt-get install -y fonts-noto-color-emoji`. It is the one system-wide change, and screenshots with empty boxes "look really bad" (the owner's words).
7. **Smoke test:** a script that opens a page containing `🚨 ⚡ 📚`, screenshots it, and the agent reads the image to confirm colour emoji.
8. Call scripts as `LD_LIBRARY_PATH=/tmp/browserkit/libs/usr/lib/x86_64-linux-gnu node script.cjs`. In scripts, `require('/tmp/browserkit/node_modules/playwright')` when the script is not inside the kit directory.

## Concrete examples

### Example 1: reference screenshots of a Wrangler app

The KubeCon planner (`KubeCon/`) runs with `wrangler dev`. The screenshot script used `devices["iPhone 13"]` and `page.clock.setFixedTime(new Date("2026-11-10T17:00:00Z"))`. The first launch failed with `libnspr4.so: cannot open shared object file`. Steps 3–5 extracted `libnspr4`, `libnss3` and `libasound2t64`. `ldd` then showed no missing libraries, and 25 screenshots were captured. The Tracks sheet showed `▯ Contribfest` until step 6 installed the emoji font. Retaking the screenshots gave `🚨 Contribfest`.

### Example 2: rendering static mockups

Three sign-in mockups were static HTML files using the app's `styles.css`, loaded with `page.goto("file:///tmp/specwork/mock/form.html")`. The same kit and launch prefix worked unchanged, and the script required Playwright by absolute path from `/tmp/specwork/mock/shots.cjs`.

## Anti-patterns

- **Trusting the environment text that says Playwright is preinstalled.** Probe first (step 1). It wasn't installed here.
- **`sudo apt-get install` of Chromium's dependencies without asking.** Libraries can be extracted into `/tmp` without root. Keep system changes to the font, with consent.
- **Installing Playwright into the project being screenshotted.** That dirties the repo and the lockfile. The kit lives in `/tmp`.
- **Accepting screenshots with empty boxes.** Always view one screenshot that contains emoji before capturing the full set.

## Acceptance criteria

- [ ] `ldd` on the headless shell, with the kit's `LD_LIBRARY_PATH`, prints no `not found`.
- [ ] The smoke screenshot shows colour emoji.
- [ ] No files changed in any git working tree (`git status` is clean, apart from the intended outputs).
- [ ] The only system-wide change is the emoji font package, and it was approved by the owner.

## Files this skill creates / modifies

- `/tmp/browserkit/` — Playwright install, downloaded `.deb` files, extracted libraries.
- `~/.cache/ms-playwright/` — the Chromium headless-shell download.
- `/usr/share/fonts/truetype/noto/NotoColorEmoji.ttf` — only with the owner's consent (step 6).
