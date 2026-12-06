# Habits — CLAUDE.md

Personal habit tracker built as a static PWA (plain HTML + CSS + JS, no build step), designed to live on the iPhone home screen. Hosted on GitHub Pages and bookmarked in Safari. All state is stored in Supabase via Edge Functions; the page itself is stateless and can be opened from any device.

---

## Stack

| Layer | Technology |
|---|---|
| App shell | `habit-tracker.html` (markup) + `css/styles.css` + `js/app.js` — no build step |
| Fonts | Inter (UI) + Roboto Mono (chips, dates, buttons) via Google Fonts |
| Backend | Supabase Edge Functions (Deno) |
| Local cache | `localStorage` — instant render on load, offline fallback |
| Hosting | GitHub Pages; bookmarked in Safari on iPhone |

---

## Supabase backend

Project URL: `https://qbyuyoiiuoaeinvfiudv.supabase.co`

Four Edge Functions, all invoked via `POST`:

| Function | Purpose |
|---|---|
| `state-read` | Returns `{ daily, weekly, zone2, socialPlans }` for a given `{ dayKey, weekKey }` |
| `state-write` | Upserts `{ dayKey, weekKey, daily, weekly, zone2, socialPlans }` |
| `state-history` | Returns `{ rows: [{ day_key, daily }] }` for a `{ fromDay, toDay }` range |
| `habit-check` | Sets one habit for one day: `{ dayKey, habit, done? }` (`done` defaults to `true`). Leaves the day's other habits and the week row alone |

Every request includes `x-habit-secret` in the header as a lightweight auth token (the secret is embedded in the JS; rotate in both places if compromised).

**`state-write` overwrites the whole week row.** Any field you omit is blanked — e.g. missing `socialPlans` wipes them. Always send the full payload (`livePayload()` does this for today).

Writes for today are **debounced 400 ms** — `saveState()` writes to `localStorage` immediately, then queues a network write. `flushSave()` sends a pending write on `pagehide` / `visibilitychange`.

The physical habit buttons in `habit-button/` also write to `state-write`, keyed by the exact habit name.

**Bonjour-hi ticks `French lesson`.** Kev's French app (github.com/kevincook0/bonjour-hi) calls `habit-check` from its server when a full Learn session is finished (every word answered; ending early or a Retry Missed doesn't count). It only ever ticks, never unticks. Use `habit-check` for any outside writer that knows about a single habit: it can't wipe other ticks or the week's social plans the way a partial `state-write` would. It reads the day, changes the key and writes the day back, so it isn't atomic, but the two steps are milliseconds apart.

**The page re-reads today when it returns to the foreground** (`refreshState()`: at boot, on `visibilitychange` → visible, and on a back/forward-cache restore). Without it, a page left in the background would send its older copy on the next tap and wipe a tick made elsewhere. How it stays safe:

- `synced` is today as the server last had it (what was read back, or the last write that landed). Whatever differs between `synced` and `state` is a change made on this page that the server doesn't have yet.
- A refresh takes the server's copy and re-applies only those differences, key by key (`daily`, `weekly`, `socialPlans`), then writes if there were any. So a tap during the read survives, and so does a tick whose write failed while offline.
- Writes are held while a read is in flight (`refreshing`, same mechanism as `plansStale`) and released when it lands or fails. Reads time out after 8 s so a frozen request can't hold writes forever.
- At a day or week rollover `ensureFreshKeys()` resets the matching part of `synced` too (the seeded workout numbers count as baseline, not as changes).
- All of today's writes go through `sendLive()`. Don't call `apiWrite(livePayload())` directly, or `synced` goes stale.

---

## State shape

```js
state = {
  dayKey:      "2026-11-01",          // YYYY-MM-DD, local time, resets at 3am
  weekKey:     "2026-10-26",          // Monday of current week
  daily:       { [habitKey]: true|false, ... },
  weekly:      { Push: "2026-11-01", Pull_log: [{ sets: [{ weight, reps }, ...], done }, ...], ... },
  zone2:       45,                    // Zone 2 bike minutes this week
  socialPlans: { mon: '', ..., sun: '' }, // this week's plans (Social page); must be sent on every write
}
```

- **Weekly done flags** (`weekly.Push/Pull/Legs`) hold the dayKey they were marked done, shown as `DD.MM` in the top nav. Weeks before the redesign stored `true` — treat any truthy value as done.
- **Skills has no stored done flag.** It's done for a week when Strava has a racket session in it (see Strava integration). Old weeks may still carry `weekly.Tennis` / `Tennis_serve` / `Tennis_strava` from earlier designs; they're ignored.
- **Workout logs** (`weekly['<name>_log']`) are arrays indexed by exercise position in `WORKOUTS`. Reordering exercises scrambles past logs. Each entry is `{ sets: [{ weight, reps }], done }`, with the set count parsed from the target ("3×12" → 3). Weeks before per-set logging stored one `{ weight, reps }` per exercise; `exerciseEntry()` reads both and fills every set from the old single value.
- **Posture 1 / Posture 2** are booleans. Days before the split only have `'Posture program'` (a 0–2 counter); `isHabitDone()` falls back to it.
- Old keys (`sym_*`, `daily_grateful`, `Work remote`, `Intervals`, …) may still be in stored data from the previous design. They're carried along untouched.

Day resets at **3:00 am local time** (`RESET_HOUR = 3`). Week rolls over on Monday at the same hour. `ensureFreshKeys()` runs on every render and clears stale keys.

---

## Navigation

Top nav with six tabs (`TABS`), rendered by `renderNav()`:

| Tab | Page | Nav tab bottom row |
|---|---|---|
| Habits | Daily checklist (default) | Progress bar: done / total |
| Push, Pull, Legs | Exercise list with per-set weight/reps + Done chip | Date done + dot (green when done); label struck through |
| Skills (shown as "Sport") | Strava racket sessions for the week + Mindset + Warm up / Cool down | One green dot per racket session this week (gray dot if none); struck through when there's at least one — no manual override |
| Bike | "Cycling": Strava week (stats, weekly volume bar, rides) + Warm up / Cool down | Progress bar: this week's Strava minutes / goal — dark, green when complete |

- **Habits header tabs**: the title is two tabs: the habit count ("0/16") and "Plans" (`page = 'Social'`). Plans is a running list from today (labelled "Today", with its date) to the end of this week, then `SOCIAL_WEEKS_AHEAD` (4) full weeks, one card per week; each row is the weekday + date and a text box. Past days of this week aren't shown (their plans stay stored). No counts, no history. Plans are stored per week row: this week in `state.socialPlans` (saved like other writes), each week ahead in `aheadWeeks[weekKey]`, read in full on every visit to Plans (shown from the `socialAhead` localStorage cache, not editable until read; dimmed if the read fails) and written under its Monday's dayKey, sending that day back unchanged (debounced 400 ms, flushed on leaving Plans / `pagehide`). At a rollover `pruneAheadWeeks()` flushes and drops the week that became current and the new fourth week is read. Enter closes the keyboard; boxes grow to fit. `renderSocial()` skips rebuilding while a box has focus. **Plans made ahead:** a new week starts blank locally, so `plansStale` holds today's writes until the server's plans are read back; otherwise the first tick of the week would wipe them. Tapping the count goes back to Habits. Swiping left on Habits opens Plans and swiping right on Plans goes back (only on these two pages; swipes starting in a text box or within 24px of the screen edge are ignored).
- **Mindset accordions** (`HABITS_MINDSET`, `SOCIAL_MINDSET`, `SPORT_MINDSET`): read-only numbered affirmations in a gray box above the list on Habits, Social and Sport. Tap anywhere on the box to expand/collapse; open state is in memory (`mindsetOpen`), collapsed on load.
- **Habits with a routine** (`HABIT_STEPS`): first tap opens the steps (row `.active`, wrapped with its steps in a raised `.open-card`), second tap checks it off and closes it. Tapping a done row un-checks it. While one is open, a tap anywhere on Habits outside its card (another habit, the Mindset box, blank space) only closes it; the top nav and the page header still work. Open state is in memory only (`openHabit`).
- **History**: tapping the date chip on Habits opens History (a list of days with a count and a completion bar; "Load more" adds 14 days). Tapping a day opens it on the Habits page, editable. The "Today" chip on History goes back. Tapping the Habits tab always returns to today.
- **Progress** (titled "Scores"): the outlined "Scores" chip on Habits and History opens `page = 'Progress'`: % of days each habit was done, with a bar. Counts past days in `habitHistory` (60 days loaded at boot, plus any "Load more"), leaving out today and any 0/N day (vacation / not logged). Its chips go to History or back to today.
- **Past-day edits** (`viewDay`) write straight to the API with no debounce. They're blocked until `state-read` for that day has returned (`viewDay.loaded`), so a past day is never written from partial data. If that day is in the current week, the write sends the live `state.weekly` so it can't roll back this week's workouts.
- **Workouts** (Push/Pull/Legs): the page opens as the plain exercise list, nothing expanded (also after leaving and coming back). At most one exercise is expanded at a time (its header row is `.active`: gray background, dark text; it and its sets are wrapped in a raised `.open-card` that sticks out past the list), showing a weight | reps cell per set. Cells are plain `<input>`s with `inputmode` so iOS shows the number pad; values save on every keystroke. Tapping the expanded exercise's row marks it done and opens the next undone one; tapping another row opens it instead; tapping a done row reopens it. A tap anywhere else on the page (outside the open card and the rows, including the title; not the Done chip or the top nav) collapses back to the list. The Done chip toggles the week (shows "Undo" when done). Leaving the page with every exercise ticked also marks the week done. `renderWorkout()` skips rebuilding the list while a set input has focus, so the minute timer / Strava fetches don't close the keyboard.
- **Warm up / Cool down checkmarks** (Skills and Bike): tap a row to check it off. Stored in `state.daily` as `{ [itemName]: true }` under `skills_warmup`, `skills_cooldown`, `bike_warmup`, `bike_cooldown`, so they reset at 3am (each session starts fresh). Keyed by item name, so reordering is safe but renaming an item drops its check.
- **Bike** shows Strava data read from `data/strava/` (relative path, so it works on Pages and a local server). Defaults to the current week (Monday 00:00 local, matching `fetch-strava.mjs`). The week chip opens **history** (`page = 'BikeHistory'`): one row per week from this week back to the oldest file in `index.json` (weeks in between with no file = no activity), 8 at a time with Load more; tapping a row opens that week; the "Cycling" chip goes back. Tapping the Bike tab always returns to this week. "Weekly volume" is total moving time on the bike, not just Zone 2. The progress bar and its label are capped at the goal (no over-goal display); the Time stat and the history rows show the real total. Ride rows show day · km and minutes; the whole row links to the activity on Strava (their brand guidelines ask for a link back). The current week is cached in `localStorage` (`stravaWeek`) so the nav bar renders before the fetch. `state.zone2` (the old manual counter) has no UI any more but is still passed through on writes.
- **Skills** works the same way from the same files: the week's racket sessions (day · sport, minutes, each row linking to Strava), a week chip that opens `page = 'SkillsHistory'` (racket minutes per week, one green dot per session), and the Skills tab always returning to this week. Bike and Skills share `pageStravaHistory`, `viewWeek[tab]`, `stravaTabOf(page)` and the loading/error rows.

---

## Design

Flat, white, bordered lists. Design tokens are CSS custom properties on `:root` at the top of `css/styles.css` — change those for design experiments.

Key tokens: `--surface` (#f1f1f1, done rows / focused set cells / active tab), `--line` (borders), `--muted` (row labels), `--green` (checks, progress), `--ink` (chips).

---

## Architecture decisions

**Plain static files.** No bundler, no framework, no npm. Adding a dependency means a `<script src="cdnjs…">` tag. Tailwind was considered and rejected: it needs a build step, and the design is already driven by the `:root` tokens.

**Don't rename `habit-tracker.html`.** It's the GitHub Pages URL the iPhone bookmark points to.

**Don't rename habit keys.** `DAILY_HABITS` entries are `{ key, label }`. `key` is what's stored in Supabase — the physical buttons and all history depend on it. Change `label` freely.

**Cache-busting.** The `<link>`/`<script>` tags in `habit-tracker.html` carry a `?v=N` query string. Bump `N` on the file(s) you changed so iOS Safari doesn't serve a stale copy.

**localStorage as the source of truth on load.** The app renders from cache immediately, then fetches from the API and re-renders. It fetches again each time it comes back to the foreground (see "The page re-reads today" above).

**Workout log defaults.** When a new week starts and `weekly` is cleared, `saveWorkoutDefaults()` copies last week's weight/rep values to `localStorage`. `seedWorkoutDefaults()` re-applies them (with `done` cleared) so the workout pages pre-fill with last week's numbers.

---

## Key constants (top of `js/app.js`)

- `DAILY_HABITS` — the 16 daily habits, in display order, as `{ key, label, everyOtherDay? }`. `French lesson` is ticked by Bonjour-hi (it can still be tapped by hand)
- **Every-other-day habits** (`everyOtherDay: true`, currently `Healthy hips`): due on a day unless done the day before, so a missed day carries over until ticked (`isDue()`). Use `habitsFor(dayKey)` / `dayScore(dayKey)` for a day's list and `done/total`, never `DAILY_HABITS.length`. Scores counts such a habit only over the days it was due. At the day rollover `ensureFreshKeys()` copies the ending day into `habitHistory` so the next day can see it
- `HABIT_STEPS` — read-only routines (`[name, detail]`) for habits that expand: currently just Mobility. Posture 1/2 are plain tap-to-check (the rehab protocol lives in Notion)
- `SOCIAL_WEEKS_AHEAD = 4` (full weeks after this one on Plans), `ZONE2_GOAL = 240` (minutes/week), `ZONE2_STEP = 15`, `RESET_HOUR = 3`
- `WEEKLY_KEY` — tab name → `state.weekly` key
- `TAB_LABELS` — display names that differ from the tab id (`Skills` → "Sport"). Tab ids are page names and state keys; rename the label, not the id
- `WORKOUTS` — Push/Pull/Legs titles and exercises (`{ name, target, unit? }`)
- `SKILLS_SECTIONS`, `BIKE_SECTIONS` — sub-nav sections (Warm up / Cool down), items as `[name, detail]`
- `HABITS_MINDSET`, `SOCIAL_MINDSET`, `SPORT_MINDSET` — affirmation strings for the Mindset accordions

---

## Open TODOs

- **No error UI for failed API writes**: writes fail silently (`console.warn`). A small toast on failure would help diagnose connectivity issues.
- **Past day that fails to load stays read-only** with no message — it just looks dimmed.
- **Workout log is per-week only**: no way to browse previous weeks' logs. `state-read` with an old `weekKey` returns them.
- **Tick habits from outside the app (paused)**: a plan for NFC stickers + iPhone Shortcuts, with a `habit-tap` endpoint that also suits hardware buttons, is in `docs/nfc-habit-tap-plan.md`. Nothing is built.

---

## File layout

```
Habits/
├── habit-tracker.html     ← markup + <link>/<script> tags (the URL the bookmark uses)
├── css/
│   └── styles.css         ← all styling; design tokens on :root at the top
├── js/
│   └── app.js             ← constants, state, Supabase sync, rendering, events
├── supabase/functions/    ← Edge Functions: state-read, state-write, state-history, habit-check
├── scripts/
│   ├── strava-auth.mjs    ← one-time local Strava OAuth; writes STRAVA_REFRESH_TOKEN to .env
│   ├── fetch-strava.mjs   ← fetches weekly rides → data/strava/*.json
│   └── lib/env.mjs        ← shared .env read/write
├── data/strava/           ← generated weekly JSON + index.json (committed by the workflow)
├── .github/workflows/
│   └── strava.yml         ← hourly fetch + commit
├── .env.example           ← Strava credential names (real values go in gitignored .env)
├── habit-button/          ← ESP8266 physical habit buttons (Arduino sketches + build guide)
├── docs/                  ← parked plans (nfc-habit-tap-plan.md)
├── weekly-prototype.html  ← older standalone weekly-view prototype
├── CLAUDE.md              ← this file
└── icon.png               ← apple-touch-icon + favicon (180×180, opaque, no alpha; white check on black). Bump `?v=N` on both <link>s when it changes
```

---

## Strava integration

A scheduled GitHub Action fetches Strava rides and commits JSON files that the Bike tab reads. There is no server.

- GitHub Pages serves the **root of `main`**, so every committed file is public — including ride names and times in `data/strava/`. Strava secrets live only in `.env` locally (gitignored) and in GitHub Actions secrets (`STRAVA_CLIENT_ID`, `STRAVA_CLIENT_SECRET`, `STRAVA_REFRESH_TOKEN`, `GH_PAT`). Never commit them and never print them.
- `node scripts/strava-auth.mjs` — one-time OAuth flow (scope `activity:read_all`); writes the refresh token into `.env`. The Strava app's Authorization Callback Domain must be `localhost`.
- `node scripts/fetch-strava.mjs` — refreshes the access token, fetches the current + previous week (Mon 00:00 → Mon 00:00, America/Toronto), writes `data/strava/<weekStart>.json` and `data/strava/index.json`. Edit `RIDE_TYPES`, `GOAL_MIN`, `WEEKS_BACK` at the top.
  - Files are only rewritten when something besides `generatedAt` changed, so `generatedAt` means "last changed", and no-op runs don't commit.
  - If Strava rotates the refresh token: in Actions it updates the repo secret via `gh secret set` (needs `GH_PAT` with Secrets read/write); locally it updates `.env` and warns that the GitHub secret is now stale.
- **Racket sessions → Skills.** `fetch-strava.mjs` also writes `racket: [{ id, sportType, startDate, movingTimeSec }]` (no names) for activities in `RACKET_TYPES` (Tennis, Squash, Padel, Racquetball). Any session in the current week makes the Skills tab done — derived on render, nothing is written to Supabase, and there's no manual override. As of Nov 2026 no racket sessions had synced from Garmin yet, so the exact Strava type Garmin uses is unconfirmed — check the workflow log's "activities in range (Type ×n)" line.
- `.github/workflows/strava.yml` — hourly at :23 + manual trigger; commits as `github-actions[bot]` with "Update Strava data". Pull before pushing locally, since the bot commits to `main`.
- Weeks here start Monday 00:00 Toronto time; the app's own week rolls over Monday 3:00 device time. Week keys (the Monday date) match.

---

## Local development

No build step, but serve it over HTTP — browsers block `fetch` of the Strava JSON from a `file://` page:

```
python3 -m http.server 8000      # from the repo root
open http://localhost:8000/habit-tracker.html
```

The app reads/writes the same Supabase project regardless of where it's opened, so **edits in the browser immediately affect live data**.

To preview without touching live data, load the page with `fetch` stubbed out (and block the Supabase host, e.g. Chrome's `--host-resolver-rules="MAP qbyuyoiiuoaeinvfiudv.supabase.co 127.0.0.1"`).
