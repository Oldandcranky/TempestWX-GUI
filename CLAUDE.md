# Working on this repo

`README.md` explains what the dashboard is and how the pieces fit. This file
is the operational half: the things a session would otherwise get wrong, or
have to rediscover by breaking something.

## Deploying

`./deploy.sh` ships this checkout to the NAS and rebuilds the container.

**It has to run from a machine on the LAN with an authorised SSH key — the
owner's Mac.** A Claude Code session in Anthropic's cloud has no route to
`10.0.0.101`, no `ssh` binary and an empty `~/.ssh`; private addresses are in
`no_proxy`, so they are attempted directly and fail. Do not offer to deploy.
Give the command as a paste-able block instead:

```bash
cd ~/Documents/GitHub/tempest-weather-monitor
git pull && ./deploy.sh
```

It **ships the working tree**, not `main`, so `git pull` first is what keeps
the wall display and the repo in step.

It never touches `docker-compose.yml`, `.env` or `data/` on the NAS. Those
hold local config, tokens and history. Anything that needs a new environment
variable therefore needs a one-off hand edit of the compose file there, and
saying so is part of finishing the change.

Extraction overwrites; it does not sync. A file deleted from the repo lives
on at `/volume1/docker/tempest` until someone removes it.

The owner often runs `git pull && ./deploy.sh` themselves after a push, so
a session that also deploys can overlap them. That is what the lock at
`/volume1/docker/tempest/.deploy-lock` is for: a second deploy waits, naming
whose deploy it is waiting on. Two unlocked runs left the dashboard with no
container on 2026-09-29. A lock from a killed deploy is taken over after ten
minutes (`STALE`), or `rm -rf` it by hand.

## This station

| | |
|---|---|
| NAS | `synologyadmin@10.0.0.101`, DS723+, app at `/volume1/docker/tempest` |
| Dashboard | `http://10.0.0.101:8444/` (`?tv` for the TV layout) |
| Location | 42.1681, −88.4281 — northern Illinois, `America/Chicago` |
| Hub | Tempest `ST-00209255`, UDP broadcast on 50222 |
| Installed | **May 2026.** The rain record starts `2026-05-23` and cannot be backfilled further — the station did not exist before it. |

DSM quirks that have already cost time: `/tmp` and SFTP are locked down, so
files go over as `tar | ssh`; `docker` is not on a non-login shell's `PATH`,
so it is `/usr/local/bin/docker`; and the image chowns `/app` to uid 10001
while compose runs the container as the DSM user, so shipped files must be
world-readable or the server reports `Missing index.html`.

## Config that is not in this repo

`docker-compose.yml` here is a template. The NAS's copy also sets, and the
repo's does not:

    TEMPEST_PLAN_DOWN / TEMPEST_PLAN_UP     plan rates for the Internet gauges
    TEMPEST_RAIN_MONTHLY                    twelve normal monthly rainfalls, inches
    TEMPEST_TEMP_NORMAL_HIGH / _LOW         twelve normal highs and lows, Fahrenheit

Secrets — the WeatherFlow token, the Google Pollen key, the Speedtest Tracker
token — are entered on the dashboard's settings page and stored server-side in
`data/tempest_config.json`. They are never sent to a browser and never belong
in the compose file.

The rain and temperature normals are NOAA's 1991-2020 monthly normals for
**Crystal Lake 4NW (USC00112048)**, 6.6 miles from the station, fetched with
`tools/normals.py` on 2026-09-19. Re-run it if the station moves; do not
guess them.

## Working on the page

`web/index.html` is the whole front end: no build step, no CDN, fonts vendored
in `web/fonts/`. Edit it directly.

- **`render()` calls `grid.replaceChildren()` every two seconds.** Any UI state
  that must survive — an open page, a cached measurement — lives in a
  module-level variable, never in the DOM.
- **The `--fit` pass** (`fitCards()`) measures each card and shrinks its type
  until the content fits. It checks *both* axes; it did not always, and a word
  running off the side went unnoticed until a screenshot caught it.
- **`.card` has `container-type: size`**, which flattens 3-D transform contexts
  in some browsers. A card flip built on `rotateY` + `backface-visibility`
  once worked headless and painted both faces on the real display. There is
  no flipping card any more (every card that has more to show opens a page),
  but be wary of anything needing a preserved 3-D context.
- **Give a card's spare room to flex**, do not reason about it. The Pollen face
  overlapped its own caption because the space was calculated rather than
  handed over. The fix, used since by the Temperature trace, is a flex child
  with a `max-height`: it takes what is going spare and overlap is impossible.
- **Settings is not rebuilt on the two-second tick** — somebody may be typing
  a key into it. `refreshSources()` updates the status dots in place instead.
  Which tab and which source are open live in module variables. Every page
  that replaces the grid (outlook, Internet, almanac, settings) pushes a
  history entry, because the TV remote's Back is history-back: a page without
  one makes Back leave the dashboard.
- **Keyboard shortcuts stand down while a field has focus.** A new shortcut
  goes inside that guard in the one `keydown` listener.
- **`.dockerignore` patterns match the whole path from the context root**, so
  `._*` catches the top level only and `**/._*` is needed for nested files.

## Winter

`core.winter_outlook`, `freezing_since` and `frostbite_minutes` hold the
thresholds (NWS: 36/32/28 °F, frostbite at −18/−32/−48 °F wind chill) and
are unit-tested with fixed dates. The forecast's `winter` block is computed
in `Dashboard.snapshot`, not at fetch time, because "tonight" changes at
midnight while the forecast is held for an hour. The Temperature card has
one caption slot; `winterLine()` decides what wins it (frostbite, then below
freezing, then the cold night coming, else comfort). `?testwinter` and
`?testwinter=now` preview it out of season.

## Logging

Everything goes through `core.log(tag, text, level)`: stdout with a time, a
ring the settings page shows (`/api/log`), and syslog when configured
(`Config.syslog`, applied by `Dashboard.apply_syslog`). Use it rather than
`print`. Levels are syslog's; pick the one Log Center should treat it as.
Fetchers log their first failure and the recovery, never every retry — keep
it that way, a flapping source must not fill the log. `docker logs -t
tempest-dashboard` on the NAS has the same lines with Docker's timestamps.
The page reports its own errors and watchdog reloads to `POST /api/log`,
which is the one write accepted without the settings header (a beacon
cannot send one); it is capped at ten a minute per address.

## The daily record

`History.days` holds one summary per day — gust, pressure range, strikes,
sunshine — beside the older `rain_days` and `temp_days`. The live feed and
the WeatherFlow sweep both write it through `History.fold`, and
`merge_day` reconciles them; it must stay idempotent, because the sweep
redoes the last week every run.

It lives in `data/tempest_days.json`, not with the samples, and
`History._write_json` is the only way anything is written: temporary file,
fsync, swap. **Never catch a save error and drop it** — a full disk once
failed silently; failures go in `_save_errors`, which is what the banner, the
Station card and `/healthz` read. A file that will not parse is set aside
(`.damaged-<when>`) and the record restored from `data/backups/`; never add a
code path that treats an unreadable file as an empty one. Readings are
screened in `StationState._screen` (live) and `History.fold` (backfill); a
record judged not real is marked in `History.struck`, never deleted.

`deploy.sh` still never touches `data/`. The NAS volume was 98% full on
2026-09-21 (383 GB free), which is the realistic way saves start failing.

A day already on record is still corrected by the sweep: `merge_temp` widens
its high and low, `merge_rain` sets a finished day's rain to WeatherFlow's
figure, up or down (never today's, which is still being added to). **Our rain
and theirs are not two readings of one thing**: WeatherFlow's record holds the
gauge after its "Rain Check" correction, the hub broadcasts it before. A day
that disagrees is not lost packets (checked 2026-12-23: 1,432 of 1,440
readings heard on a day with a quarter of the rain). The owner chose theirs.
It is lowered only when they saw as much of the day as we did. Do not go back to skipping days that have a
figure; a day seen for its last ten minutes has one.

**If the sweep learns to keep a new field, raise `Backfill.SWEEP_KEEPS`.**
That is what makes an already-swept archive get walked again; without it the
new field only ever starts from the day it was deployed.

The almanac's date arithmetic lives in `History.almanac`, takes `today=`, and
is unit-tested against made-up years. Keep it there rather than in the page.
The page supplies only the normals and the reader's round numbers.

## The AI status record

`AiHistory` keeps `data/ai_status_log.json`: for each service, seconds seen
operational, degraded and down per local day, and the incidents. It records
what the fetchers saw, so **time not seen must never count as up**: past
`GAP` between two sightings, a deploy or an unreachable page counts as
nothing, and an incident that hid is flagged `approx_*`. Keep it that way; a
record that improves when the NAS restarts is worse than none.

It writes through `History._write_json`, so a failed save lands in
`_save_errors` and reaches the banner and `/healthz` like the daily record's;
a file that will not parse is set aside and never treated as empty.

The days before the live record began are filled once per service from the
provider's own record of past incidents (`parse_history`, `AiHistory.backfill`,
driven by `Dashboard._backfill_ai`). Three rules keep that honest. Only days
before the first live day are written, and they are **set, not added to**, so
it can be redone. A record is complete only from its oldest incident, so days
before that are left alone: a day with no incident on a list that does not
reach it proves nothing. And a source that cannot say whose incidents they were
is **refused, never read as clean**; that is the difference between an empty
history and a false one.

The sources differ. Claude's is Statuspage's incident list. Gemini's is Google's
feed, which lists every Workspace product. **ChatGPT's is not OpenAI's incident
list**, which carries no components and so cannot say what was ChatGPT's: it is
the per-component impacts embedded in the status page's HTML
(`ChatGptStatusFetcher.parse_page_history`), the list the page draws its bars
from, scoped by the component ids the page's layout lists under ChatGPT. That is
scraping Next.js's data stream, which OpenAI can change at will. It runs once
and fails soft (`<service> history unavailable` in the log, the live record
untouched), so keep it that way and never let it feed anything live. The unit
tests are `ReliabilityRecord` and `ServiceHistory`; the page has a section of
its own in `tests/viewports.js`, fed a fixture written there.

Claude counts only claude.ai, the API and Claude Code
(`ClaudeStatusFetcher.COUNTED`), at the owner's request on 2026-10-08: the
Console's usage charts had held the card amber for a day and a half. **If a
service stops counting a component, name it in the fetcher's `DROPPED` and
raise both its `SCOPE` and `AiHistory.BACKFILL_KEEPS`.** The first recounts the
days already watched (`AiHistory._narrow`), dropping only incidents whose parts
are all in `DROPPED`, so a counted component recorded under an old name stays;
the second refills the history before them. With either missing, the old count
lingers for ninety days. Narrowing can be recounted from an incident's parts;
widening cannot, because a component that did not count was never recorded.

## Tests

`tests/run.sh` — unit tests plus a headless-browser geometry pass. Run it
before pushing anything that touches the page or the card logic. **It takes
about two minutes and prints nothing while a section is running**, so a slow
run and a hung one look the same from outside. Two things deal with that:

- Every result line carries how long its section took, and the last line is
  the total against the budget (`113s of a 240s budget`).
- It kills itself at `TEST_BUDGET_S` seconds (default 240), naming the
  sections still running, and `run.sh` kills it outright twenty seconds later
  if it could not. Raise the budget only when the suite has honestly grown.

When running it from a Claude session, stream it — `Monitor` with a `grep
--line-buffered` on `ok  |FAIL|budget|out of time` — rather than piping it
through `tail`, which shows nothing until the end. The owner watched a silent
eight-minute run and reasonably concluded it had hung.

**A run that goes silent past both cut-offs means the Mac slept.** Sleep
freezes the suite and both of its timers together, so neither fires and
nothing is printed. It happened on 2026-09-21, on battery at 18%, a minute
into a run. Check before debugging the tests:

```bash
pmset -g log | grep -E "Entering Sleep|DarkWake" | tail
```

The timers deliberately count elapsed running time, not the wall clock: a
wall-clock deadline would kill a healthy run every time the lid closed.

Sections run four at a time (`TEST_LANES`), and independent page loads inside
a section go through `abreast()`. Each page spends three seconds settling, so
a new test that loads pages one after another adds its whole length to the
run; in a row, the suite had reached eight minutes. The one `solo` section
times a held press and runs alone so a busy machine cannot blur it.

`tests/state.json` is a captured dashboard state, deliberately hostile: the
longest ISP name, the widest pollen word, every card switched on. The
geometry pass renders against it rather than against live demo data, whose
numbers drift with the clock and made the suite answer differently on
identical code. If you add a card or a field, recapture it.

## Testing the page by hand

There is a headless Chromium here, and using it is the difference between
shipping a bug and catching one. Two of the three UI bugs that reached the
wall display would have been caught by measuring instead of reasoning.

```js
const { chromium } = require('/opt/node22/lib/node_modules/playwright');
const b = await chromium.launch({ args: ['--no-sandbox'] });
```

Run the real server alongside it — `python3 tempest_server.py --demo` — and:

- **Intercept `/api/state`** with `page.route()` to inject a state rather than
  trying to make a fetcher fail. It exercises the real render loop.
- **Seed `tempest_history.json`** to fake a record: rain days, temperature
  days, sample series. That is how a year of rainfall or a fresh install gets
  tested.
- **Tap with `tapLive(page, sel)`** (in `tests/viewports.js`). The two-second
  rebuild detaches elements constantly, so `page.click()` and
  `element.screenshot()` fail with "element is not stable". `page.$eval` is
  no cure either: it finds the element in one round trip and runs on it in
  another, so now and then it clicks a detached card, whose tap never reaches
  the listener on `#grid` or `#outlook`, or reads an empty computed style.
  Query and act inside one `page.evaluate`. Screenshot with
  `page.screenshot({clip})` instead.
- **Measure at several viewports** — 414, 1024, 1280, 1920, 1920×720, 2560 —
  and assert `scrollHeight - clientHeight` *and* `scrollWidth - clientWidth`
  are zero on `.card-body`, plus `--fit` where it matters.
- **`getBoundingClientRect().width`**, not `scrollWidth`, for inline elements.

Do not kill the demo server with `pkill -f "tempest_server.py --demo"` — the
pattern matches the shell's own command line and kills the session. Use:

```bash
ps -eo pid,args | awk '$3 ~ /tempest_server.py/ && $4=="--demo" {print $1}' | xargs -r kill
```

## Git

History is linear and has no merge commits anywhere. **Merge pull requests
with rebase.** Commit messages explain why, not what; the diff covers what.

Every change gets a bullet at the top of the current version's section in the
README changelog.

## Verifying a deploy

The server reports `sha256(web/index.html)[:12]` as `ui` in `/api/state`, and
`deploy.sh` compares it against the same digest computed locally before it
calls a deploy finished. Its `verify what landed` step hashes the file *on the
NAS* before building, which separates "the files never arrived" from "the
container did not restart" — two failures that otherwise look identical.

Every run writes a transcript to `deploy-logs/` (gitignored, last twenty
kept). On failure the log also gets a diagnostic sweep of the NAS. That file
is the thing to ask for when a deploy goes wrong.

The page reloads itself when `ui` changes, so the wall display picks up a
deploy without being touched.
