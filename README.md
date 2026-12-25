# Tempest Weather Dashboard

A self-hosted dashboard for a [WeatherFlow Tempest](https://weatherflow.com/tempest-weather-system/)
station. It listens for the hub's UDP broadcasts on your own network and
serves a web page you can open from anything — or leave up on a TV.

No account, no API key and no `pip install` for the station data itself. It is
Python standard library throughout, and the page has no build step and pulls
nothing from a CDN.

Built to run on a NAS. It runs on a Synology DS723+.

**Author:** Chris Goodman &nbsp;·&nbsp; Built with [Claude](https://claude.ai) (Anthropic)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![Version](https://img.shields.io/badge/Version-3.5.0-orange) ![License](https://img.shields.io/badge/License-MIT-green) ![Dependencies](https://img.shields.io/badge/Dependencies-none-brightgreen)

![The dashboard running on a Synology NAS](docs/dashboard.png)

*Live station data, thirteen cards, dark and light themes. Units — °F / °C /
K, mph / km/h / m/s / kts, and so on — are chosen on the settings page and
remembered per browser, so the TV and your phone can disagree.*

---

## Quick start

```bash
python3 tempest_server.py --lat 45.4215 --lon -75.6972   # your own coordinates
```

Open `http://<that-host>:8444/`. The server prints the addresses it can be
reached on when it starts.

No hub to hand? `--demo` synthesises a plausible day — warmest mid-afternoon,
sun following the clock — so the whole dashboard has something to show.

```
tempest_core.py      measurements, meteorology, sun and moon, history, UDP listener
tempest_server.py    the web server, and the forecast, alert and backfill fetchers
web/index.html       the dashboard — one file, no build step, no CDN
web/fonts/           Weather Icons (SIL OFL 1.1), vendored
web/favicon.svg      tab icon, with PNG fallbacks beside it for iOS
Dockerfile           for Synology Container Manager
docker-compose.yml
deploy.sh            ship this checkout to the NAS and rebuild
```

---

## What is on it

Thirteen cards. Pick which ones you want and drag them into the order you like —
the grid rearranges itself for however many you choose.

| Card | Shows |
|---|---|
| **Temperature** | Now, 24-hour min and max with the times they happened, 24-hour change, hourly trend, feels-like, humidity, dew point, and a comfort read — or, in season, the frost line: the cold night coming, how long it has been below freezing, the wind chill and its frostbite time |
| **Wind** | Average and gust with the day's peak, a live rapid-wind hero, a compass strip that slides under a fixed marker, Beaufort force, 24-hour wind run and steadiness |
| **Pressure** | A dial scaled to the 24-hour range, hourly rate of change, barometric tendency, min/max/span, and an outlook line |
| **Rainfall** | Current rate, today and yesterday, month and year to date |
| **Astronomy** | Sunrise, sunset, time to the next, a daylight arc with the sun on it, UV with its WHO band, brightness, solar radiation, moonrise, moonset, phase and the next new and full moon |
| **Forecast** | Current conditions, today's high, low and precipitation chance — or snowfall, on a snow day — and a three-day strip |
| **Records** | Hottest and coldest with dates, for the month, the year and all time, over a band showing the station's whole range, with the year's strongest gust and wettest day. A tap opens the almanac |
| **Lightning** | Strikes today, nearest, last strike, last hour and last three hours |
| **Radar** | Live radar for your location |
| **Air quality** | US AQI on a banded scale, with PM2.5, PM10 and ozone (Open-Meteo, no key) |
| **Pollen** | Tree, grass and weed indices with the season's active allergens (Google Pollen, key needed) |
| **Internet** | Download and upload from a self-hosted Speedtest Tracker, with a health word driven by packet loss, jitter and latency under load rather than by speed. A tap opens the Internet page |
| **Station** | Battery voltage and charge, station and hub firmware, uptime, signal strength, and any sensor faults |

Four more pages, each behind an icon in the footer:

- **Ten-day outlook** (`d`) — the full forecast, each day's range drawn against
  the ten-day span so a warm spell or a cold snap reads at a glance. Tap a
  day for its hours: temperature and feels-like, the chance of rain, nights
  shaded, a cell every three hours, and a line saying when the rain comes.
  Today is the next 24 hours. Tap the day again, or Back, for all ten.
- **Radar** (`w`) — full-screen weather map.
- **Lightning** (`l`, or a tap on the Lightning card) — the storm strike by
  strike: how far each was and when, which way it is heading, the all-clear,
  and ninety days of the record.
- **Almanac** (`a`, or a tap on the Records card) — where today stands in the
  station's own record: today against the normal and against this day last
  year, the year drawn as a band of daily highs and lows over the normal
  range with the rain standing on the floor, the dry streak, the warmest day
  since, first and last frost, the station's records for gust, rain, pressure,
  lightning, sun and temperature swing, and a column for each month. The
  button at its foot opens the **year in review**: the year's hottest,
  coldest, windiest and highest UV, its longest dry and wet streaks, the days
  at 90° or 20°, and its rain, lightning and sun. In January it shows the
  year just finished. Back, or a tap, returns to the almanac.
- **Settings** (`s`) — four tabs: the card layout; this browser's units,
  theme and TV layout; every data source with whether it is working and its
  key; and the daily record, how the server was started, and the version.

Switching between them uses the browser's native View Transitions, so there is
no animation library involved.

---

## Hosting it on a Synology NAS

### The one thing that will bite you

The hub **broadcasts** over UDP. Broadcasts do not cross Docker's bridge
network, and they do not cross subnets or VLANs. So the container must use
`network_mode: host`, and the NAS must be on the same subnet as the hub.

A bridged container starts cleanly and then sits at "no hub seen yet" forever.
The page says so after a minute rather than leaving you guessing.

### Deploying over SSH

Enable **Control Panel → Terminal & SNMP → SSH**, then:

```bash
# 1. authorise your key (you are asked for the DSM password once)
ssh-copy-id -i ~/.ssh/id_ed25519.pub YOURUSER@YOUR-NAS
ssh YOURUSER@YOUR-NAS 'chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys; chmod 755 ~'

# 2. ship the files. DSM restricts SFTP, so stream a tar over ssh
tar czf - tempest_core.py tempest_server.py web Dockerfile \
    docker-compose.yml .dockerignore \
  | ssh YOURUSER@YOUR-NAS 'mkdir -p /volume1/docker/tempest && \
      tar xzf - -C /volume1/docker/tempest'

# 3. tell the container which host user owns ./data
ssh YOURUSER@YOUR-NAS 'cd /volume1/docker/tempest && mkdir -p data && \
  printf "PUID=%s\nPGID=%s\n" "$(id -u)" "$(id -g)" > .env'

# 4. build and start
ssh YOURUSER@YOUR-NAS 'cd /volume1/docker/tempest && \
  /usr/local/bin/docker compose up -d --build'
```

Your DSM account needs to be in **administrators** (for SSH) and **docker** (so
`docker` works without sudo — Container Manager adds administrators to it).
Check with `id`.

### Updating it afterwards

Step 1 is the only part you do once. After that `deploy.sh` is the same four
steps in one command, run from a machine on the LAN whose key the NAS knows:

```bash
NAS=YOURUSER@YOUR-NAS ./deploy.sh
```

It ships the code, fixes the permissions, rebuilds, and then waits until the
NAS is actually serving the page you just sent — the server reports a digest
of `web/index.html` in `/api/state`, so "deployed" means the new page is up,
not merely that docker exited zero.

It deliberately leaves `docker-compose.yml`, `.env` and `data/` alone. Those
hold your location, your units, your tokens and your history, and they are
meant to differ from what is in git.

Every run writes a transcript to `deploy-logs/`, gitignored, last twenty kept.
The terminal shows one line per step; the log holds every command, its whole
output, its exit code and how long it took, plus the local tar and ssh
versions and a listing of what was shipped. When a step fails the log also
gets a diagnostic sweep of the NAS — container state, the last eighty lines
of container log, free space, and any shipped file the container's uid cannot
read. That last one is worth knowing about: it is the "Missing index.html"
failure, and it looks like a much more interesting bug than it is.

The step called **verify what landed** hashes `web/index.html` where it
arrived, before the build starts. Without it a stale page has two causes that
look identical from the outside — the files never arrived, or they arrived and
the container did not restart. With it, the run says which.

`NAS`, `APP`, `PORT`, `DOCKER` and `TRIES` can all be overridden from the
environment.

Three DSM quirks worth knowing:

- `/tmp` and SFTP are locked down, hence `tar | ssh` rather than `scp`.
- `docker` is not on the `PATH` of a non-login shell; use `/usr/local/bin/docker`.
- The bind-mounted `data/` belongs to your DSM user, so the container has to
  run as that uid. That is what `.env` is for — without it the container starts
  and then cannot write its history.

### Container Manager instead

Copy the folder to `/volume1/docker/tempest`, edit `docker-compose.yml`, create
the `.env`, then **Container Manager → Project → Create**. If DSM's firewall is
on, allow inbound TCP on your port and UDP 50222.

---

## Configuring it

Most things can be set two ways: on the server, or from the settings page. The
settings page wins, because it is written to `tempest_config.json` at runtime.

| Flag | Environment | Default | Meaning |
|---|---|---|---|
| `--host` | `TEMPEST_HOST` | `0.0.0.0` | Address to bind to |
| `--http-port` | `TEMPEST_HTTP_PORT` | `8444` | Web server port |
| `--udp-port` | `TEMPEST_UDP_PORT` | `50222` | Hub broadcast port |
| `--lat` / `--lon` | `TEMPEST_LAT` / `TEMPEST_LON` | unset | Station location, for sun, moon, forecast, alerts and radar |
| `--name` | `TEMPEST_NAME` | station serial | Label in the footer |
| `--slots` | `TEMPEST_SLOTS` | six cards | Which cards, in order |
| `--wf-token` | `TEMPEST_WF_TOKEN` | unset | WeatherFlow token for history backfill |
| `--speedtest-url` | `TEMPEST_SPEEDTEST_URL` | `http://127.0.0.1:8080` | Base URL of your Speedtest Tracker instance, for the Internet card |
| `--plan-down` | `TEMPEST_PLAN_DOWN` | `0` | Advertised download rate in Mbps, so the card can show what fraction you are getting |
| `--plan-up` | `TEMPEST_PLAN_UP` | `0` | Advertised upload rate in Mbps |
| `--rain-normal` | `TEMPEST_RAIN_NORMAL` | `0` | A normal year's rainfall where you are, in inches, so the Rainfall card can fill against it. NOAA publishes these |
| `--rain-monthly` | `TEMPEST_RAIN_MONTHLY` | unset | The same thing month by month — twelve figures in inches, January first, comma separated. Overrides `--rain-normal`, and makes the card's pace mark honest |
| `--temp-normal-high` | `TEMPEST_TEMP_NORMAL_HIGH` | unset | Twelve normal monthly high temperatures in Fahrenheit, January first. Drawn behind the Temperature trace |
| `--temp-normal-low` | `TEMPEST_TEMP_NORMAL_LOW` | unset | Twelve normal monthly lows, also Fahrenheit. Both are needed or neither is used |

> `python3 tools/normals.py LAT LON` prints all three lines from NOAA's
> 1991-2020 normals for the nearest station, keyless. Use it rather than guess.
| `--data-dir` | `TEMPEST_DATA_DIR` | beside the script | Where history is written |
| `--demo` | `TEMPEST_DEMO` | off | Synthetic weather, no hub |
| `--no-forecast` | `TEMPEST_NO_FORECAST` | on | Disable the forecast fetch |
| `--no-alerts` | `TEMPEST_NO_ALERTS` | on | Disable weather alerts |
| `--no-observations` | `TEMPEST_NO_OBSERVATIONS` | on | Stop asking the nearest NWS station what is falling (the snow, sleet and freezing rain the Tempest cannot see) |
| `--no-nws` | `TEMPEST_NO_NWS` | on | Stop fetching the National Weather Service's written forecast for the outlook |
| `--obs-stations` | `TEMPEST_OBS_STATIONS` | two nearest | NWS stations to ask what is falling, e.g. `KDPA,KDKB` |

> Prefer the settings page for the token. `docker-compose.yml` is committed to
> git; `tempest_config.json` is gitignored and written `0600`.

### Units and keys

Units are a *starting* choice — click any big number to cycle it, and that
browser remembers. Temperature, wind, pressure, rain and distance are all
independent.

| Key | Action |
|---|---|
| `d` | Ten-day outlook |
| `w` | Radar |
| `s` | Settings |
| `t` | Light / dark |
| `f` | TV layout |
| `Esc` | Back to the cards |

---

## Where the data comes from

**Your hub, over UDP.** Everything on the Temperature, Wind, Pressure,
Rainfall and Lightning cards is measured by your own station. Nothing leaves
your network for any of it.

**Computed locally.** Sunrise, sunset, moonrise, moonset, moon phase and the
next new and full moon are worked out on the machine from your latitude and
longitude — no network call. Dew point, heat index, wind chill, Beaufort
force, wind run and barometric tendency likewise.

**Open-Meteo**, for the forecast. Free, no account, no key. It is cached to
disk and reused, so restarting costs nothing, and `--no-forecast` turns it off.

**The US National Weather Service**, for active alerts. No key. Outside NWS
coverage it simply returns nothing.

**WeatherFlow**, optionally, to backfill history. The hub only broadcasts what
is happening now, so without this the 24-hour figures and the monthly and
yearly totals only count from when the dashboard started. Give it a personal
access token and it fills in your station's real record — daily rainfall,
daily highs and lows, and each day's peak gust, pressure range, strike count
and sunshine — back to the day the station was installed.

**Anthropic, OpenAI and Google's status pages**, for the AI status card.
Public, no key and no account: `status.claude.com`, `status.openai.com`, and
Google's Workspace status dashboard, polled every two minutes.

### Endpoints

| Path | Returns |
|---|---|
| `/api/state` | Everything, in canonical units (°C, mb, m/s, mm, km) |
| `/api/wind` | Just the live wind — a few dozen bytes, polled often |
| `/api/series` | The slow half of the state: the 24-hour series and the forecaster's words |
| `/api/hours` | Ten days of hourly forecast from the current hour, each stamped with its true instant |
| `/api/days.csv` | The whole daily record, one row a day. `?temp=F&wind=mph&pres=inHg&rain=in` choose the units |
| `/api/record` | The all-time records, what has been struck from them, and whether the record is being saved |
| `/api/check` | `POST {"source": …}` with the settings header: fetch one source now and report what happened |
| `/api/log` | The last few hundred log lines and the syslog status; `POST` a page error report, or `{"test": true}` for a test line |
| `/api/almanac` | Streaks, season marks, records, a row per month, a year of daily rows and the year in review. `?warm=&hot=&frost=&cold=` set the thresholds, in °C |
| `/api/config` | The card layout, whether each key is set (never the key), and what the server was started with |
| `/healthz` | `{"ok": true, "health": "live", "saving": true}` — `saving` is false when history cannot be written |

`/api/state` is a stable shape. If you want to feed this into Home Assistant,
Grafana or a script of your own, poll that.

---

## Staying up

This is meant to sit on a screen nobody touches, so it looks after itself.

- If the hub listener thread dies, the server notices within thirty seconds
  and rebuilds it.
- If the page loses contact for four minutes it reloads, and it refreshes once
  a day when healthy. Reloads are rate-limited across page loads, so a server
  that is genuinely down cannot cause a loop.
- The last observation is saved and restored, so a restart comes back
  populated rather than blank for a minute. Freshness still reflects real
  packets only — the dot never lies about how old the data is.
- The container is `restart: unless-stopped` with a healthcheck.

## On a TV

Add `?tv` for the big-screen layout: larger type throughout, no cursor, no
controls. `f` toggles it. With the controls gone, settings is behind the
clock: hold it for a second, or click it three times.

The whole page drifts through a few pixels on a slow cycle, and TV mode pulls
peak brightness back slightly. Both reduce the risk of burning a static layout
into an OLED. It reduces the risk rather than removing it — a sleep schedule on
the TV itself still does more.

### Checking the alert banner

Severe weather alerts appear above the cards, coloured by severity, worst
first. Extreme is filled rather than outlined — at TV distance a tornado
warning should not read as the same thing as a small-craft advisory.

You will mostly see nothing, which is the point. To check it renders on your
screen without waiting for weather, add `?testalert`:

| | |
|---|---|
| `?testalert` | one sample of every severity |
| `?testalert=extreme` | just that one |
| `?testalert=minor,unknown` | the quieter end of the scale |

Samples are prefixed `PREVIEW` so they cannot be mistaken for live warnings.

---

## Requirements

- Python 3.8 or later, standard library only
- A Tempest hub on the same LAN subnet
- No GUI toolkit, so it runs headless on a NAS or server
- Optional: the [Inter](https://rsms.me/inter/) font; without it the page falls
  back to the platform UI font

## Files it writes

All live in `--data-dir`. Everything but the daily record is safe to delete
and is rebuilt. The daily record is rebuilt from WeatherFlow's archive if you
have given a token, and otherwise `backups/` holds the only other copies —
include the data directory in whatever backs up the NAS.

| File | Contents |
|---|---|
| `tempest_history.json` | 48 hours of samples. Disposable |
| `tempest_days.json` | **The daily record**: each day's rainfall, high and low, peak gust, pressure range, strikes and sunshine. About 300 bytes a day, kept for a century |
| `backups/tempest_days-YYYY-MM-DD.json` | A dated copy of the daily record: thirty days of them, and the first of every month for good |
| `tempest_config.json` | Card layout and the WeatherFlow token (`0600`) |
| `tempest_server_state.json` | Today's strike count and the last observation |
| `tempest_forecast.json` | The last forecast, so a restart does not re-hit the API |

Each viewer's unit and theme choices live in that browser, not on the server,
so the TV and your phone can differ.

## Security

There is **no authentication**. Anyone who can reach the port can view the
dashboard and change the card layout. Keep it on your own network; do not
forward the port to the internet.

The WeatherFlow token is write-only: stored `0600` and never included in any
response, so a browser can set or clear it but never read it back. Settings
writes require a header that a cross-site form cannot set, and the Origin is
checked against the Host.

---

## Changelog

### v3.5.0
- **Speed tests are shown at the time they ran.** Speedtest Tracker sends its
  times in UTC without saying so, and they were read as the dashboard's own
  zone: six hours late in a Chicago winter, five in summer.
- **A finished day's rain is WeatherFlow's figure**, up or down. WeatherFlow
  corrects the gauge afterwards ("Rain Check"), and the hub broadcasts the
  raw reading, so the two differ on many wet days. The larger used to be
  kept, which made totals that were neither. Today's rain is still the raw
  gauge, and settles once the day is over and swept.
- **A deploy no longer hangs on a dead connection.** `deploy.sh` only timed
  out while connecting; a link that died afterwards was waited on for ever.
  It now gives up after about twenty seconds of silence and says so. A slow
  build is not cut short.
- **The year in review**, behind a button at the foot of the almanac: the
  year's extremes with their dates, its longest dry and wet streaks, how many
  days reached 90° or fell to 20° (30° and −5° in Celsius), and its rain,
  lightning and sun. The almanac says where today stands; nothing said what
  the year had been, and the longest streak was not kept anywhere to see. In
  January it is the year just finished.
- **A day we only half saw is corrected.** The backfill skipped any day that
  already had a high and low, so September 6th, which the server was up for
  only the last minutes of, kept a high of 62° and a low of 62° although the
  day averaged 71°. Highs and lows are now widened to WeatherFlow's, and the whole archive is walked
  once more to put right the days already wrong. Those figures are screened
  for glitches first, and the reading at a midnight two requests share is
  counted once.
- **More on the iPhone Duo's inner screen.** Unfolded, three cards carry
  more than they do anywhere else: Temperature shows its 24-hour trace, Air
  quality adds a second row (nitrogen dioxide, sulphur dioxide, carbon
  monoxide, dust), and the Forecast shows six days ahead instead of three.
  Those three get the room rather than every card growing — Temperature and
  Air two rows tall, the Forecast the full width — and the grid packs densely
  so nothing gapes, which can move a card a place earlier. The extra content
  is built only in the Duo layout and hidden on its cover, so the wall
  display and the desktop are exactly as they were, down to the page itself.
- **A long outlook caption shrinks a little before it is cut.** In Inter, the
  font the page asks for first, a winter line ("Hard freeze Tue · Snow 8.4 in ·
  Warmest … · Words: NWS LOT …") ran 4% past a full 1920 screen and lost its
  end. The caption hides its own overflow, so `fitCards()` never saw it. It
  now scales down by up to 15% to stay on one line, and past that the ellipsis
  still cuts it on a narrow screen. The test had only ever measured it in
  DejaVu Sans, which it skips, until the cloud image gained Inter.
- **Taps in the geometry suite can no longer miss a rebuilt card.**
  `page.$eval` finds an element in one round trip and runs on it in a second,
  and the grid and the outlook are rebuilt every two seconds. A card replaced
  in between was clicked while detached, so the tap never reached the listener
  on `#grid` and the page stayed shut. Reading its computed style gave an empty
  string. That was the reliability page's unstable failure, about once in 750
  calls and more often under four lanes. Taps on the grid and the outlook now
  go through `tapLive()`, which finds and clicks in one `page.evaluate`.
  The hover check had a second race. A card rebuilt under a pointer that had
  not moved came up unhovered, and the suite's three-second settle put the
  check right over the 4 s rebuild. It now reads only from the card the
  pointer arrived on, and moves the pointer again if that card was replaced.
- **The failed-save test fails the save as root too.** It made its folder
  read-only, which root writes straight through, so in the cloud container
  the failure it is about never happened. It now blocks each file's temporary
  copy with a directory, which no user can open as a file.
- **The alert-end test no longer depends on the host's time zone.** It built
  "9:45" with the host's local clock against an end written as -05:00, so on
  a UTC machine 9:45 came before the 9:30 end and the test failed. It now
  gives its instants the same offset as the alert. The code was never wrong.
- **An iPhone Duo layout.** `?duo`, or the Appearance toggle, turns the page
  into a phone app for Apple's foldable, and is remembered on that device
  from then on. The cover screen (folded) keeps the phone layout's one card
  per screen, led by the Forecast; the inner screen (unfolded) gets the whole
  dashboard two across, scrolling freely. Safari on the Duo cannot tell a
  page which of its two screens it is on — the Viewport Segments and Device
  Posture APIs are off by default — so the split is by width alone, at
  540px, well clear of either screen's real width. The look follows Apple's:
  SF type, rounded raised cards, a frosted footer, and the system's light or
  dark until the Theme control is touched. It is scoped under the same 720px
  bound as the existing phone layout, so the wall display and the desktop are
  untouched whether or not `?duo` is on. No new container config.
- **Tap a day on the outlook for its hours.** Its plot gives way to that day's
  temperature and feels-like hour by hour, the chance of rain as bars, nights
  shaded, and eight cells a day, with a caption saying when the rain comes or
  goes, a freeze, the high, the low and the worst gust. Today means the next
  24 hours. Back on the remote returns to the ten days, then to the cards;
  moving between days does not add steps. The hours come from the same
  Open-Meteo answer as the days, so a day's peak is the high in its cell, and
  are fetched from `/api/hours` when the outlook opens rather than ridden
  along every two seconds. Open-Meteo labels hours with the offset in force
  when it is asked, which puts every label after a clock change an hour out;
  the server takes that offset back off, and the page places hours by the
  wall clock so the day the clocks go back still reads 12, 3, 6, 9. While a
  day is open the forecaster's words step aside: they are about tonight and
  tomorrow, and on a letterboxed screen the hours otherwise got no plot.
- **The Temperature card says when its sensor is wet.** A wet Tempest reads
  low: rain on the housing cools the sensor by evaporation, so it reports
  something nearer the wet-bulb temperature than the air. Through a day of
  rain on 2026-10-15 it sat 2 to 4.4°F under the airport every hour and agreed
  within a degree once it dried — which, beside a correct forecast high, made
  the forecast look wrong. While it is raining or the humidity is 94% or more
  the caption reads "Sensor wet · may read a few degrees low"; a winter
  warning still outranks it. `?testwet` previews it.
- **Four holes in that change, found by a review after it shipped.** A
  history refill counted its first day from midnight, though Anthropic's list
  begins at its first incident, so a real degradation that had dropped off the
  list was overwritten as fine; the first day now counts from that incident.
  A recount drops only incidents on components named as no longer counted,
  so one on a renamed component that still counts stays. A history that names
  components but none of Claude's is refused rather than read as months of
  Claude being fine, and a counted component missing by both id and name is
  logged and shown by Check now rather than dropping out silently. A clock
  that steps back no longer has the same minutes counted twice.
- **Claude's AI status counts claude.ai, the API and Claude Code, not the
  Console or Cowork.** All six share Anthropic's status page, and the
  Console's usage charts running late held the card at Degraded for a day and
  a half while all three were fine. They are found by id, so a rename does
  not lose one, or by name, so a replacement does not. The days already
  watched are recounted once, on the first start: an incident that touched
  only the Console or Cowork goes, and so does the time it was counted bad,
  except where a day shares that time with a kept incident and the two cannot
  be told apart, when it stays counted bad. The days before are filled again
  from Anthropic's incident list by the same rule, and days that list no
  longer reaches go back to grey rather than stay counted the old way.
- **The reliability page's phone table keeps two pixels of slack** inside the
  card's padding, so the fit pass's one-pixel allowance cannot land in it at
  the hours when the start times run widest.
- **A Lightning page** (`l`, or a tap on the Lightning card): the storm strike
  by strike, distance against time over the last three hours, so a storm
  coming in is a run of dots sloping down to you. Earshot is shaded, the
  summary says which way it is going and when it is all clear, the strikes
  are counted by distance, and ninety days of the record sit underneath with
  the year so far and the busiest day. With nothing about it shows the last
  storm the station kept. The station now keeps two days of strikes, up to
  3,000, across restarts; it kept 200, and only 50 survived a deploy.
- **The Lightning card counts down to the thunder and says which way the storm
  is going.** A strike within ten miles sends a ring out from the cloud at the
  speed of sound, reaching you when the thunder should, with "Thunder in 9 s"
  counting down. From the last half hour of strikes the caption says *Getting
  closer · 15 → 7 mi*, *Moving away* or *Holding steady*, and an **All clear**
  time takes a cell until thirty minutes after the last strike in earshot, the
  NWS rule. `?teststorm=closer`, `away` and `thunder` preview them.
- **The AI reliability page's incident list stays inside the card on a
  phone.** At 414 wide, "20m so far" ran through the card's padding to touch
  its edge, and the fit pass did not notice: scrollWidth counts no padding.
  The table is now as wide as its columns plus that padding, so running into
  it is overflow the fit pass shrinks the type for, and its columns sit a
  little closer.
- **Each service on the AI reliability page has a Status page button**:
  status.claude.com, status.openai.com and Gemini's history on Google's
  Workspace dashboard, for the detail behind an incident. It began as a small
  arrow on the name, which went unnoticed. Not on the TV.
- **A reissued alert that moves its end time is one banner.** Chicago sent the
  same Hydrologic Outlook twice, ending 3 PM and 4 AM, and withdrew neither;
  the newer is shown.
- **The AI status card's button lights on hover**, like the other cards with a
  page, and the reliability page shows it can be clicked away.
- **The AI status card has the page button** in its top-right corner, like
  Forecast, Records and Internet, so it shows it has a page behind it.
- **The map page is the same radar loop, full screen.** It was Windy's
  embed, paused behind a play button; now it plays the card's loop in step
  with it, with a bar along the bottom for the two hours. A tap anywhere on
  it comes back, as on the other pages, and the TV walks home from it after
  a while. Its tiles are made when it opens and dropped when it closes, to
  spare a TV's memory. Windy is gone from the dashboard.
- **The Radar card no longer flashes, and it moves.** It embedded Windy, and
  the card being rebuilt every two seconds moved that iframe each time,
  which reloads it: a flash every two seconds, and Windy's loop never got as
  far as playing. The card now draws its own: the last two hours of
  RainViewer radar in ten-minute frames, cross-fading one into the next with
  a pause on the newest, over Esri's dark grey map with the station at the
  centre and the place names on top. It is never rebuilt; the page swaps the
  other cards in around it. A tap anywhere on it opens the full weather map,
  and Back (the TV remote's included) comes home.
- **The AI card's pulse can be your own heartbeat.** Settings → Data sources
  → AI status takes an ECG file from an Apple Health export
  (`electrocardiograms/ecg_….csv`). The server finds every beat in it and
  keeps two things: the gaps between the beats, and the average shape of an
  ordinary one. The pulse then glows at the moments your heart beat in that
  recording, early beats and pauses included, on a loop the length of the
  recording, and the beat on the line is drawn in your beat's shape. The
  name and birth date in the file's header are never kept; the profile lives
  in `data/` with the other settings, never in the repo, and a switch turns
  it off.
- **Only one deploy runs at a time.** Two started seven seconds apart, one
  from a laptop checkout and one from a Claude session, and their two
  container rebuilds each removed the other's, leaving the dashboard down.
  `deploy.sh` now takes a lock on the NAS before shipping anything; a second
  deploy says whose it is waiting for and goes when the first is done. The
  lock is let go however a run ends, and one left by a deploy killed outright
  is taken over after ten minutes.
- **The AI status card has a heartbeat.** A pulse line along the bottom of the
  card shows when the status pages were last read: each reading puts a beat
  at the right edge, and it drifts left over the two minutes until the next
  one, with the age beside it. While readings arrive, the beat glows in a
  slow lub-dub about once a second, so it reads as alive from across the
  room; the drift and the glow are moved by the graphics chip, so both stay
  smooth on the TV. It takes the colour of the worst status on the card. If every status page is out of reach it flatlines in amber and says
  "No pulse" once, where the card used to repeat "Can't reach the status page"
  under all three lines; a single page out of reach keeps its own note. The
  server now sends how often it reads them, so the page does not keep its own
  copy of the interval.
- **The phone footer fits at every hour.** From 10 to 12 o'clock the clock's
  extra digit pushed the TV button off a 414px screen, and on a 390px iPhone
  it was cut off at every hour. Nothing left of the buttons could shrink: the
  station name had already been squeezed to nothing. On a phone held upright
  the footer now drops the seconds and the station name, which never had
  room, so "12:59 AM  Wed, May 27" is whole down to 390px; narrower, the date
  gives way, never the clock or a button. A test pins the clock to 12:59:59
  AM on a Wednesday in May, its widest, and measures 360 to 500px.
- **`deploy.sh` warns before shipping the wrong thing, and never fails
  silently.** It says when the checkout is not `main` or is behind
  `origin/main`, since a forgotten `git pull` would put an older page over a
  newer one; "uncommitted" now counts only shipped files, so an edited README
  no longer trips it. The Python is syntax-checked before anything is sent, so
  a typo fails on the laptop rather than crash-looping with the wall dark. ssh
  never prompts (a prompt landed mid-line and came back for every connection)
  and gives up on an unreachable NAS after ten seconds. Losing the NAS while
  checking what landed, or running outside a git checkout, used to end the run
  with no word of why; both say so now. It keeps twenty logs, as it always
  claimed to, not twenty-one.
- **The reliability page's incident table reads cleanly.** Its columns line up:
  it was a grid per row, each sizing its own columns, and is one grid now. The
  headings say what the columns are (Started, Service, State, Duration,
  Affected); a start is a date, not a weekday; the state is a coloured dot and
  a word rather than bold capitals; a long list of components is cut to a few
  names and "+N more", fewer on a narrower screen, with the hostname a status
  page adds left off and the whole list in the tooltip; "~" marks an
  approximate duration and the note under the table says so. The shares are
  labelled "Fine". Nothing on the page shrinks to fit any more: the table
  sliced its last row in half on a small screen, and the ninety-day strips
  were flattened; the type shrinks instead. The server now keeps up to twenty
  component names per incident, not six, so "+N more" counts right, and a
  history filled under the old limit is filled again once.
- **The AI status line in settings says how fresh it is.** "Working · fetched
  2m 18s ago", like the other sources, using the oldest of the three readings
  so it only reads fresh if every service is.
- **ChatGPT's history is read from the status page's own data.** Its backfill
  was refused, correctly: OpenAI's incident list carries no components, so it
  cannot say which incidents were ChatGPT's and counting them all would blame
  ChatGPT for the API and Codex. The page draws its bars from a list of
  per-component impacts embedded in its own data, and that is read instead,
  for the components its layout lists under ChatGPT, joined per incident. It
  is complete only from the oldest impact in that list, and if the page cannot
  be read with confidence nothing is filled in.
- **The reliability page starts with history, and shows no share until an hour
  has been seen.** The days before the dashboard began watching are filled in,
  once per service, from that service's own record of past incidents: Claude's
  Statuspage incident list, Google's feed for Gemini, and for ChatGPT the
  status page's own per-component impacts, as far back as each reaches. Only days before the first live one are written, so
  it never touches what was watched, and doing it again changes nothing.
  Overlapping incidents count once, at the worse state. OpenAI's incident
  list says nothing of components, so it cannot say which incidents were
  ChatGPT's; the page's own data can, because its bars are drawn from a list
  of impacts, one per component. Those on the components OpenAI's layout lists
  under ChatGPT are used. If that data cannot be read with confidence,
  nothing is filled in rather than guessed. And a week
  that has had five minutes seen shows a dash, not "0.0%": a share appears
  once an hour is behind it.
- **AI reliability: how often each service has been degraded or down.**
  Tapping the AI status card opens a page with, for Claude, ChatGPT and
  Gemini: how it is doing now, the share of time it was fine over 7, 30 and
  90 days, ninety days as a strip of coloured days, and the latest incidents
  with how long they lasted and which components were involved. It records
  what the dashboard saw of each status page, every two minutes, in
  `data/ai_status_log.json`, and fills the days before it began from each
  status page's own list of past incidents. Time it could not see, a deploy or an unreachable page, counts as nothing
  rather than as up, and an incident whose start or end that hid is marked
  "~". A share is rounded down, so a day with any time down is never 100%. It
  is the status pages' account, which is late and leaves out short blips, not a
  measurement of whether the services worked for you.
- **The layout tests now include the AI status card.** The captured state's
  card list did not have it, so the fourteen-card layouts were being measured
  without it; they are measured with it now.
- **The log follows the AI status services.** Each says when it changes
  state, like the alerts do: "operational → degraded performance" at notice,
  an outage at warning, and "back to operational after 12m", and nothing at
  all while it stays fine; one found down at start is said, one found fine is
  not. ChatGPT says when it falls back to its fixed list of names, with the
  reason, and when it returns to the page's own group. Switching a service on
  or off, or pointing it at another address, is logged too. A failing fetch
  was already logged once, with its recovery, under "claude status",
  "chatgpt status" and "gemini status".
- **Check now says how ChatGPT's components were chosen.** "ChatGPT operational
  (from the page's own group)" when OpenAI's layout was used, or "(from the
  fixed list of names: the page's grouping was not usable)" when it fell back,
  in which case the API's Login counts too. Claude and Gemini count everything
  there is, so they say nothing.
- **ChatGPT means exactly what OpenAI's page calls ChatGPT.** Its summary is
  a flat list in which two components are both named "Login" and new ones
  appear over time, so picking ChatGPT's parts by name was wrong twice: it
  missed ChatGPT Work, Codex in ChatGPT Desktop, Compliance API and Sites, and
  it counted the API's Login. The page's own layout, which it serves
  separately, names the ChatGPT group by component id, and that is what is
  read now. If the layout cannot be read, the fifteen names are the fallback
  and both Logins count; if neither finds anything the line is an error, not
  green.
- **AI status: switch each service on or off, and change where it is read
  from.** Settings → Data sources → AI status has a tick-box and an address
  for Claude, ChatGPT and Gemini. Unticking one stops fetching it and drops
  its line from the card; an empty address is the built-in one, and a filled
  one is for when a status page moves. Saved on the server, so the TV follows.
  The grey line under a service naming its open incident is gone: a line that
  is not operational says so in its colour and word, and the incident title
  could not always be tied to the part of the service that was down.
- **The Claude card is now an AI status card: Claude, ChatGPT and Gemini.**
  One line each, with the word in green, amber or red. It replaces the
  per-component list, so the tick-boxes in settings are gone. ChatGPT is
  OpenAI's ChatGPT components only, picked out by name because its page lists
  them flat beside the API and Codex; if OpenAI renames them the line says
  none were found rather than showing green. Gemini is the Gemini app, read
  from Google's Workspace status feed, where it is fine unless an incident on
  it is still open. Each service is fetched on its own, so one page being
  unreachable greys only its own line. The card keeps its old id, so a saved
  layout still finds it.
- **Shorter names on the Claude card.** Statuspage names two components with
  their address in brackets ("Claude API (api.anthropic.com)"), which ran into
  the status word and was cut off. The bracket is dropped where the status is
  read, so the card, the settings tick-boxes and Check now agree. Component
  ids are untouched, so saved choices still apply.
- **The winter geometry test no longer fails on a bare Linux host.** Its
  check that the outlook caption is not cut off on a full screen measures
  text, and a host that falls back to DejaVu Sans renders capitals about 15%
  wider than any font the display has, so it failed there and passed on the
  Mac. That one check is now skipped, with a note in the output, when the page
  was rendered in DejaVu Sans; everywhere else it runs as before.
- **A Claude card: is it up?** Polls Anthropic's public status page
  (`status.claude.com`, Statuspage's keyless JSON) every two minutes and
  shows the worst state among the components you use, any open incident's
  title, and each component on a line. It polls rather than taking a
  webhook, since a webhook would need the status page to reach a LAN
  address. Settings → Data sources → Claude status has a tick-box per
  component; with none chosen, all are reported. A status page that cannot be
  reached is shown as such — the last word is kept and the dot goes amber —
  and is not mistaken for an outage. The card is not lit by default: turn it
  on in Layout.
- **A log worth reading, and a syslog to send it to.** The container's log
  was twelve lines a day, all from start-up: a data source failing for six
  hours left no trace, nothing the page did was ever heard of, and settings
  changes went unrecorded. Every line now carries a time and a syslog
  severity, and there are lines for what matters: a source's first failure
  and its recovery with how long it was down, but not every retry; alerts
  appearing at their own severity — a tornado warning is critical, an
  advisory a notice — and ending; the hub going quiet and coming back;
  lightning within five kilometres; the frost line lighting and the first
  time below freezing each day; every settings change and record strike
  with the address it came from; and the page's own script errors and
  watchdog reloads, reported by the browser, so a broken television shows up
  in the log. Settings → Record and about → Logging shows the last few
  hundred lines without an SSH session.
- **Syslog**, from the same panel: a server, port and protocol, off by
  default and pointing at the NAS when switched on, with a "Send a test
  line" button. RFC 3164 over UDP or TCP, standard library only, fire and
  forget. A Synology's Log Center listens on UDP 514 and can search, keep
  and mail on the lines by severity. Optionally one line a minute with the
  station's readings as key=value pairs, for a syslog server used as a
  store.
- **The Internet card opens its page instead of turning over.** It was the
  one card with a second face, reached by a flip no other card had, while
  the Forecast and Records cards open a page on a tap. A tap on it opens the
  Internet page now, and a tap anywhere on that page comes back. What the
  back face alone had — the week's range of speeds and the server that
  answered — is on the page.
- The Internet page's and the almanac's plots keep their scale and legend
  in a row above the drawing rather than laid over it. On a phone the lines
  reach the top of a short plot, and "Down — Up —" with a card behind it was
  hiding the very peaks it was naming; the almanac's legend sat on its rain
  bars the same way.
- **The big numbers are no longer buttons.** Tapping a card's hero figure
  cycled its unit, which was for a long time the only way to change one and
  a thing nobody would find. Every setting lives on the settings page now,
  and a tap on a card means what the card says it means.
- **Check now, on every data source.** The status lines say whether the
  last scheduled fetch worked; this asks for one right now and says what
  happened — how long it took, one line on what came back ("10 days; now
  12.5 °C"), or the failure in full with its HTTP code. For the hub it
  counts the last minute's packets by type and where they came from, or
  says what to check when there are none. A success refreshes the card. It
  never shows a request URL or a response body, because the WeatherFlow
  token travels in one and can come back in the other. Behind the same
  header as a settings write, since a fetch costs the outside service a
  call. Not shown in the TV layout.
- Settings, after a review: the second tab is "Display"; the TV layout note
  sits under its row instead of pushing the label out of line; the keyboard
  list has a narrow key column and names the clock and Escape's second
  duty; an opened data source no longer leaves an empty band under its key;
  the start-up panel names the observation stations actually in use; the
  About buttons say what they do and include the winter preview; and the
  daily record's duplicate backfill line is gone.
- **Alerts stay on the cards, and stop when they end.** A banner showed on
  every page — settings, the almanac, the outlook — and stayed until the
  weather service dropped it, which can be a while after its end time. Now
  only the cards page carries them, except an Extreme one, which stays on
  every page because being on the almanac is no reason not to hear about a
  tornado; and an alert is gone the moment its end passes, by the page's own
  clock, whatever the feed still lists.
- **Winter readiness.** Northern Illinois, and the first frost due.
  - **The frost line.** The Temperature card's last line turns to winter
    when winter has something to say, on the weather service's thresholds:
    "Frost likely tonight · low 34°" at 36 °F, "Freeze" at 32, "Hard
    freeze" at 28, from the forecast's next few nights — tonight being the
    lower of today's and tomorrow's minimum, since the coming night's low is
    mostly tomorrow morning's. Once it happens: "Below freezing since
    2:10 AM", from the station's own readings. With a wind chill of 20 °F
    or less the line names it, and at the chart's frostbite marks it says
    how many minutes exposed skin has. The comfort line comes back for the
    rest of the year.
  - **Snow on the forecast**, which the station cannot measure and the
    forecast can: the Forecast card's precipitation cell reads "Snow 3 in"
    on a snow day, the day strips carry a snowflake and the amount, the
    ten-day plot stands snow bars on its floor with a freezing line where
    the scale crosses it, and the caption gives the total. Inches or
    centimetres as the reader keeps rain.
  - `?testwinter` previews the week ahead — a hard freeze and snow — and
    `?testwinter=now` the night it has arrived; both are in `/testall`.
- **An alert opens to what it says.** The banner gave the event and the end
  time and nothing more; the statement's own words — "locally dense fog will
  reduce visibilities to one quarter mile or less" — were fetched and thrown
  away. A tap on a banner opens them, with any instruction in bold, when it
  was issued, the office and the counties; a second tap, or Escape, closes
  it, and a wall display closes it by itself after a minute and a half.
  `?testalert` previews carry sample text.
- **One banner per statement.** The office issued a fog statement at 7:04,
  then again at 7:08 with a typo fixed, and never withdrew the first; the
  wall showed two identical banners. Alerts for the same event from the
  same office ending at the same time, whose text says the same thing, are
  folded into one — the newest — which says how many times it was issued.
  Two different statements ending together stay two.
- The server accepts a burst of connections instead of resetting the sixth:
  the standard library's default backlog is five, and a household of screens
  reloading after a deploy, or the test suite, opens more than that at once.
- **The Internet page no longer believes the tool's impossible numbers.**
  The Ookla CLI recorded an upload latency of 3,251,667,954 ms — thirty-seven
  days — on a test that moved 816 Mbps, and a packet loss of 86.6% on one
  that moved 754 Mbps. Both were taken at face value: the first set the
  week's "worst under load" and flattened the latency chart onto the floor,
  the second its "worst loss". A latency over ten seconds is not one the
  line could have; heavy loss on a test fast enough to prove the packets
  got through is the probe's mistake, not the line's. Both are left out,
  the page says how many it left out, and the card's verdict uses the same
  rules. Light loss, and heavy loss on a slow test, are still believed.
- **Striking a record asks first, and cannot cascade.** One press struck it,
  and the Hottest row's button then sat in the same place with the next
  hottest day behind it: four presses in a row struck a July heatwave and a
  hot September day, and the almanac's year showed gaps where they had
  been. The first press now arms the row, a second press on a different
  button does it, and what was just struck stays where the row was, offering
  "Put back", rather than the next record moving in under the cursor.
- **The layout is arranged, not listed.** The Layout tab was a list with
  ticks and arrows beside a small drawing of the grid it made; the drawing is
  now the editor. The panels that are lit are the dashboard, in the shape the
  wall will show it, and the dim ones in the tray underneath are what is
  left. A click lights a panel or puts it out. Dragging moves one — onto
  another to take its place, in from the tray, out to it — and so do the two
  arrows each lit panel carries, which show on hover and always on a
  television or a touch screen, since a remote cannot drag and not every
  phone can. Each panel wears its card's own icon and colour. Saved as it
  changes; the last lit panel stays lit.
- **Settings can be reached on the TV.** The TV layout hides the footer's
  buttons, which left settings behind an `s` key no remote has. Hold the
  clock for a second — it fades while held, so a hand on a remote can see the
  press has been noticed — or click it three times. The second way is there
  because a television may report a held button as nothing but a click when
  it is let go. The clock and date are one padded target, since a remote's
  pointer finds a small one hard.
- **The settings page, rebuilt.** It had grown a section at a time into one
  column 640 pixels wide and 2,100 tall, on screens three times that width.
  Four tabs now — Layout, This screen, Data sources, Record and about — each
  a grid of panels that takes the width it is given, and it reopens on the
  tab it was left on.
  - **The TV's Back button left the dashboard.** Settings was the one page
    without a history entry, and the remote's Back is history-back. It has
    one now, and a Done button.
  - **A key with an "s" in it closed the page it was being typed into**, and
    one with a "t" changed the theme on the way. Shortcuts stand down while a
    field has the focus.
  - **The layout saves as it changes**, as dragging a card on the dashboard
    always did; the Save button's way lost the change if you left without
    pressing it. Every target is at least 44 pixels where the checkboxes
    were 14, and the last card cannot be switched off.
  - Cards are listed by the names on the cards — "Station" and "Air quality",
    not "hardware" and "air" — with a line saying what each shows, and "needs
    a key" on the two that do, which opens the key.
  - **Data sources says what is working.** "Status: configured" only ever
    meant something had once been typed into the box; a dead key read the
    same as a live one. Each source — the hub, WeatherFlow, the forecast, the
    weather service, air quality, pollen, Speedtest — has a dot and a line
    from the same report the cards use, kept live while the page is open, and
    opens to its explanation and its key.
  - **This screen**: units, theme and TV layout, which belong to the browser
    and were reachable only through footer icons a finger wide — the units
    only by knowing the big number on a card is a button. The rain unit can
    be chosen again; it had been left following the server since its figure
    stopped being a tap target.
  - **How the server was started**, read-only: station name, location, plan
    rates, normals, the Speedtest URL, each with the variable that sets it.
    Finding out used to mean SSH. And an About panel with the version, the
    deployed page's digest and the preview links.
  - The nine "Not real" buttons fold away behind "Review the records".
- **The daily record is looked after.** It is years of data at three hundred
  bytes a day, and there were four ways to lose it without being told.
  - It shared a file with the 48 hours of samples, rewritten whole every five
    minutes with nothing flushed. It has its own file now,
    `tempest_days.json`, flushed to the disk before it replaces the old one.
  - A file that failed to parse was treated as no file, and overwritten with
    an empty one at the next save. A file that cannot be read is set aside
    under a dated name, the record is restored from a backup, and the page
    says so. If it cannot even be moved, it is never written to.
  - A failed save failed in silence, so a full disk meant cards that looked
    healthy for days while nothing was kept. It is on the banner, on the
    Station card, and in `/healthz` as `saving`. Less than 500 MB free where
    the history lives is said before it becomes a failure.
  - There was one copy. A dated copy is made every day in `data/backups`:
    thirty kept, and the first of each month for good. A record that has
    collapsed is not copied, or thirty empty backups would push out every
    real one.
- **One bad reading is no longer a record for years.** A reading outside what
  the sensor can mean at all is dropped, and so is a jump no real air makes
  in a minute — unless the next readings agree, in which case it was the
  truth and is believed at the third. The card keeps the last good value.
  The backfill is screened the same way. The Station card says how many were
  dropped today.
- **A record that was never real can be struck** (Settings → Daily record).
  Each all-time record is listed with its date and a "Not real" button; the
  next best takes its place, on the cards, the almanac and the totals. The
  number is marked rather than deleted — deleted, the backfill would only put
  it back — and can be put back.
- **The daily record as a spreadsheet**: `/api/days.csv`, from the almanac or
  the settings page, in the units of whoever asks, with the unit in every
  column header. Every figure is as recorded; a struck reading is still there
  and named in the last column, since an export that quietly dropped numbers
  could not be checked against anything.
- The daily record keeps a century rather than eleven years. At this size
  there was no reason for it to forget.
- The Records card's "this month" outline takes the end of the bar when the
  month's range comes within a few percent of it. A month whose high was one
  degree under the record left a stub of red past the outline, which was true
  and looked like the bar bleeding through.
- **The test suite has a clock and a kill switch.** It had grown to eight
  minutes, one page load after another, printing nothing while a section
  ran — indistinguishable from a hang, and twice taken for one. Sections now
  run four at a time and their page loads side by side, which brings it under
  two minutes; every result line says how long its section took; and past
  `TEST_BUDGET_S` (240 seconds) the run stops itself and names what was still
  going, with `run.sh` killing it outright if it cannot.
- **The scale bands' labels sit under the bar, on every card size.** Records,
  Air quality and Station each draw a coloured bar with figures beneath it.
  The figures were placed at 1.15 em of their own font size, under a bar
  measured in a different one, so they cleared it only on cards where the two
  sizes happened to agree; on a large card they rode up onto the colours,
  grey on a gradient. This is also what the AQI scale's "300+" was doing when
  it looked clipped. Everything in a band is now measured against one font
  size. The Records card's "this month" outline hugs the bar instead of
  boxing in the labels beneath it, and when today's reading is near either
  end of the record it takes that end's label rather than printing over it.
- **The station remembers its days.** History was 48 hours of samples plus
  each day's rain and its high and low; everything else about a day — its
  strongest gust, how low the pressure fell, how many strikes, how much sun —
  was gone on the third morning. Each day now leaves a summary behind, kept
  for about eleven years, built from the live feed as it arrives. With a
  WeatherFlow token the sweep fills in every day back to the install date: it
  walks the archive once more, by itself, the first time this version runs.
  Where both saw a day, extremes are a union — the higher gust is the day's
  gust whoever measured it — and totals come from whichever watched more of
  it, so a day the server was restarted halfway through is made whole.
- **An Almanac page** (`a`, the book in the footer, or a tap anywhere on the
  Records card): today against the normal and against this day last year;
  the year as a band of daily highs and lows over the normal range, with the
  rain as bars on the floor and a gap where a day is missing rather than a
  guess; the dry or wet streak; "warmest day since…", said only when it has
  been a week or more; first frost, or last frost in the first half of the
  year; the station's records for gust, rain, pressure, lightning, sunshine
  and the widest swing in a day; and a column a month with its average high
  and low and its rain against normal. The arithmetic is the server's, under
  unit tests, since it is exactly the kind that is wrong by one. The round
  numbers are the reader's: a Fahrenheit screen asks about 80° and 90° days,
  a Celsius one about 25° and 30°. Fetched when opened, like the Internet
  page, and a TV left on it walks back to the cards by itself.
- The Records card carries the year's peak gust and wettest day. A short card
  cannot hold four rows at a readable size, so it sheds them by height: those
  two first, the almanac having them a tap away, then the month once there is
  an all-time row to stand in for it.
- **Every storm was counted twice.** A strike reaches the dashboard as an
  event the moment it happens and again inside the next observation's count
  for the minute, and both were added to "strikes today". Events still count
  at once, so the card is not a minute behind the flash; the observation now
  adds only what the events missed, and a strike heard on the edge of the
  minute is carried to the next observation once.
- On a phone the Internet page opened a screen below where anyone was
  looking. The outlook's phone styles set `display` on the bare element,
  which outranked the rule hiding it, so an empty screen-high outlook sat
  under the cards and above every other page. The geometry tests now check
  that a page opens at the top and that a hidden one takes no room.
- Changing page while another page change was still animating logged an
  "Uncaught (in promise)" each time; the skipped transition's promises are
  now caught. The page changed correctly either way.
- The rain record was capped at 800 days, so "all time" would have started
  forgetting in the station's third summer. It keeps the same eleven years as
  the rest of the daily record.
- **The forecaster's own words on the outlook.** The ten-day page was
  numbers and icons; it now carries the National Weather Service's written
  forecast for the station's grid square — "Tonight: showers and
  thunderstorms before 1am…" — for the next two periods, from the keyless API
  the alerts already use. It is the local office's forecast rather than a
  global model's output, and it reads across a room. Fetched every half hour
  and served with the slow half of the state. `--no-nws` turns it off.
- "Today" on the outlook is the local date. It was taken from the UTC date,
  which at 11 PM here had already rolled to tomorrow.
- **The two-second snapshot is a tenth of the size.** It was 35 KB, and 28 KB
  of that — the 24-hour series and the Internet card's week of tests — changes
  once a minute and once an hour, yet went to every screen every two seconds:
  1.5 GB a day each. Those now ride `/api/series`, which the page asks for
  every thirty seconds and folds into each snapshot before drawing. The live
  poll is 4 KB. The TV's browser was the client this mattered most for.
- **The normals are NOAA's now.** Everything that says "normal" — the rain
  gauge's percentage, the outlook's dashed band, the temperature
  comparisons — was measured against twelve estimates typed into the compose
  file. `tools/normals.py` fetches NOAA's official 1991-2020 monthly normals
  for the nearest station with all three (here Crystal Lake, 6.6 miles away)
  and prints the three compose lines, keyless. The temperature guesses were
  within a degree or two; the rain was not — June's normal is 5.26 inches, not
  4.0, and the year is 39.4, not 37.7 — so the gauge had been generous.
- A speedtest the Ookla CLI never ran — "Cannot read from socket", "An
  unexpected error occurred" — no longer counts as a failed test of the line.
  A week of them scattered across every hour is the tool being flaky, not an
  outage, and they were reading as *degraded* and *down* on the card. They are
  counted separately ("3 didn't run"), drawn grey rather than red, and a run
  of three in a row still reads as down, because an outage stops the tool too.
- **The Lightning card has a picture at last.** Rings at 5, 10, 20 and 30
  miles with the station at the centre, and a storm cloud on the ring that
  matches the nearest recent strike, flashing as often as the strikes come.
  Inside five miles in the last ten minutes it fills the sky and the whole
  card lights with each strike — that caption stays plain, since it is the
  one weather on here that matters in the next ten minutes. After a week of
  nothing, Franklin's kite is still up the tree. `?teststorm=overhead`,
  `nearby`, `quiet` or `kite` previews each; `/testall` has all three.
- **An Internet page** (`n`, or the footer icon, or "The last week" on the
  card's back): a week of tests full-screen — speed against the plan, latency
  idle against under load, failed tests marked on the floor, the medians and
  the worst of each, and the last eight tests each linking to its own result
  on speedtest.net. Its week is fetched when the page is opened, not ridden
  along with every snapshot, and held for a few minutes.
- The Internet card's own window is a week rather than a day: one bad
  afternoon says little, and a week says whether the line is getting worse.
  Windows that run to days are now said in days, not "168h".
- The Internet card's back carries a link to Speedtest Tracker itself, for
  the detail the card will not show. The server knows its tracker as
  `127.0.0.1`, which means nothing in a browser on the sofa, so the link is
  rebuilt around whatever address the page was opened on. Not shown on the
  TV, where a second tab is no use to a remote.
- The results request asked for `per.page`, which Speedtest Tracker ignores —
  it was taking the default 25 and that happening to cover a day. It now asks
  the way the API documents, `page[size]`.
- The wind card's tree keeps leaning in strong wind. It stopped at 9° — about
  16 mph — so a gale bent it no further than a stiff breeze and only shook it
  faster; it now reaches 20° at around 37 mph. Ordinary days are unchanged,
  the formula below 7 m/s being the same one. A new test flies a 24 m/s wind
  at five screen sizes to check the tree still paints inside its card.
- The Pollen card's in-season list may take up to three lines instead of being
  cut off after one — eight plants in season fitted on no card size. (The AQI
  scale's "300+" label, suspected of the same, measured fine: it only looks
  clipped where it tucks under the end of the colour bar.)
- The captured test state had drifted from what the server sends. Its pollen
  block was an old format, so the Pollen card was measured drawing nothing;
  its air-quality block was an error, so that card had only ever been
  measured saying "unavailable". Both now carry the live shape at deliberately
  hostile values — "Very High" everywhere and eight plants in season; an AQI
  of 187 with three-digit readings — along with the Internet fields and the
  station report added since. The tests shift every timestamp with the clock,
  so "tested 5m ago" stays five minutes however old the file gets.
- What is falling now comes from the **two** nearest NWS stations by actual
  distance — here DuPage (21 mi, south-east) and DeKalb (22 mi, west), with
  Huntley between them, so snow arriving from the west shows at DeKalb first.
  If either reports snow it is snowing; the heavier report wins, the nearer on
  a tie; one station down leaves the other working. Nothing closer reports
  precipitation type — Schaumburg's station has no such sensor, and Lake in
  the Hills feeds no network. `--obs-stations KDPA,KDKB` pins them.
- **Snow, which the Tempest cannot see.** Its rain sensor feels drops strike
  the unit; snowflakes land too softly to register, and its own report knows
  only rain and hail. So the nearest National Weather Service station — found
  from the station's coordinates, keyless, checked every ten minutes — says
  what is falling, with the forecast model standing in if that station goes
  quiet. Either is believed only when the Tempest reads 35°F or colder, since
  the airport can be twenty miles away. Snow drifts down behind the Rainfall
  card, leaning hard in any wind; heavy snow builds a snowman, piece by piece,
  in a drift (*Snowman weather*); a blizzard — a Blizzard Warning, or heavy
  snow in 35 mph gusts — sends a yeti in a scarf trudging across (*Stay
  inside*). Freezing rain hangs icicles along the top of the card; sleet falls
  as pellets. While snow falls the card says the gauge under-counts it, which
  is the hardware, not the dashboard. The card keeps its name: its totals
  are still rain. `?testrain=snow`, `heavysnow`, `blizzard`, `freezing` and
  `sleet` preview each, and `/testall` steps through them.
- **`/testall`** loops through everything the dashboard can show — rain from
  light to the ark, hail, the alert banner, the six pollen faces, the tree in
  rising wind, the Internet card turned over and the ten-day outlook. Click
  the orange tag at the bottom to move on (the arrow keys go either way);
  `?dwell=N` makes it advance by itself instead, and `?tv` gives the TV
  layout. It works on a copy of the live state and saves
  nothing: dragging is off, so it can never overwrite your card order.
- **Rain you can see.** While it is raining, drops fall behind the Rainfall
  card — more and faster as it gets heavier, leaning with the station's own
  wind, and bouncing pellets when the Tempest reports hail. At the weather
  service's "heavy" (7.6 mm/h, about 0.3 in/h) a puddle rises along the
  bottom and a duck in a rain hat bobs on it: *Duck weather*. At "violent"
  (50 mm/h, about 2 in/h) the ark sails across — Noah on the bow with his
  staff, giraffes, an elephant and a lion at the windows, and the dove with
  its olive branch: *Consider building an ark*. `?testrain=light`,
  `moderate`, `heavy`, `violent` or `hail` previews each without waiting for
  weather. Reduced motion stills it all.
- The headers' own click wiring is gone — the whole-card listeners cover
  them now. (The flip icons were hidden on the TV for an afternoon; the owner
  preferred them, so they are back everywhere.)
- On a phone, alerts sit just above the footer instead of at the top. iOS 26
  Safari draws its address bar over the top of the page, see-through, and
  with the page resting on the first card the banner sat blurred behind it.
  The footer's spot is proven visible, and the alert now stays in view on
  every card rather than only the first; each card shrinks by the banner's
  height so it still fills exactly one screen.
- A web app manifest with 192 and 512 pixel icons, for anything that pins the
  page as a tile or an app rather than a tab — an LG TV's browser showed a
  plain globe for it. The tab icons were all too small for that.
- **Alerts say when they end, centred.** The banner printed NWS's headline —
  the event name a second time, the issue time, and the end time last — and
  clipped it with an ellipsis, so on the TV the part that mattered was the
  part cut off. It now reads `FLOOD WATCH  until tomorrow 7:00 AM  NWS
  Chicago IL`, centred, using the hazard's end time where NWS gives one and
  the message's expiry where it does not. On a phone it wraps to a second
  line rather than cut anything.
- **A hold is a grab, not a tap.** Once Forecast opened the outlook from a
  tap anywhere, pressing and holding it to move it — then letting go without
  moving — opened the outlook instead, and the card had lost its grab cursor,
  so rearranging felt broken. Dragging itself never broke (measured: the same
  events and the same saved order as before). A press held half a second now
  counts as a grab across every card, a click straight after a drag is
  ignored, and the grab cursor is back.
- A tap anywhere on the Internet card turns it over, and anywhere on the
  back turns it back — not only the header. Nothing on either face is
  clickable, so a tap cannot have meant anything else. The header and its
  button still work, and still turn it exactly once.
- A tap anywhere on the Forecast card opens the ten-day outlook, not just a
  tap on its header — the same big target on the way in as on the way out.
  It started as TV-only, since that is where the header is hard to hit with
  a remote's pointer, and was widened to every screen by choice. So was the
  way out: a tap anywhere on the outlook closes it on every screen.
- **Three ways back from the outlook, none needing aim.** The remote's Back
  button closes it — opening it adds a history entry, so Back works the way
  it does on any page, and a phone's back swipe with it. A tap anywhere on
  the outlook closes it too (TV-only at first, since widened to every screen); nothing there is clickable, and the
  header was a thin strip to hit with an LG pointer. And a TV left on the
  outlook returns to the cards by itself after three minutes without input.
  Every exit goes back through the same history entry, guarded so two at
  once cannot go back two steps — which, tested without the guard, took the
  browser off the dashboard entirely.
- The geometry tests now cover the ten-day outlook: opened from the Forecast
  header as a TV would, measured like the cards, with the band labels
  checked against the plot, each other and the drawn forecast lines, and
  closed again from its own header. The captured test state had no forecast
  at all, so the Forecast card had only ever been measured saying
  "unavailable"; it now carries a deliberately hostile ten days —
  three-digit highs, double-negative lows — that crosses the normal band at
  both ends.
- `tests/run.sh` finds Playwright on the Mac as well as in the cloud image —
  a global `npm i -g playwright` now runs the geometry half instead of
  skipping it. It had the cloud's path written into it twice.
- **The outlook's dashed band says what it is.** The ten-day plot printed
  its scale in the corners — the highest and lowest value drawn — and left
  the dashed band, the normal range for the time of year, unlabelled. People
  read the corner figures as the normals. The corners are gone; each dashed
  line is labelled `normal 73°` at whichever end, and on whichever side,
  keeps it clear of the forecast lines.
- **Tap the Forecast card's header for the ten-day outlook**, and the
  outlook's header to come back — the same affordance as the Internet card's
  flip. TV mode hides the footer, so this is the only way in there, and
  without the way back a tap would strand the display.
- **One polling loop instead of five.** Forecast, air quality, pollen,
  Speedtest and alerts each had their own copy of the same retry-with-backoff
  thread, differing only in the wording of an error. They share a
  `PollingFetcher` base now, so the contract the card dots read — a success
  replaces the data and clears the error, a failure keeps the data and sets
  one — is written down once rather than five times slightly differently.
  The forecast's deliberately faster retry survives as an override, with a
  test to stop anyone flattening it.
- **Tests.** `tests/run.sh` runs both halves: unit tests for the logic that
  turns numbers into a word on a card, and a headless browser that renders
  every card at six viewports and asserts none of them overflows, overlaps
  itself, or paints outside its own box. The geometry half is measured
  against a fixed captured state rather than live demo data, because demo
  numbers drift with the clock and a suite that answers differently on the
  same code is worse than none. It found a real overflow on its first run.
- **The dot on each card means that card now.** It was one station-wide
  light drawn nine times, so the Pollen card sat green because the *hub*
  was broadcasting, whatever Google's API was doing. Cards fed by a fetcher
  — Forecast, Air quality, Pollen, Internet — now show that fetcher:
  amber when it is serving its last good reading because the newest attempt
  failed, which is the state you would otherwise never catch, since a card
  showing yesterday's pollen count looks exactly like one showing today's.
  Cards fed by the hub keep the hub's light, which was always right for
  them. Astronomy is worked out from the location and the clock and cannot
  fail, so its dot is simply live.
- **The Rainfall gauge shows the difference, not a hairline.** The mark for
  a normal year was one pixel of grey, which measured 1.6:1 against the blue
  it usually sits on — half the 3:1 a graphical object needs, and invisible
  from a sofa. It is now a two-pixel dashed white line, and the gap between
  it and the water is filled: brighter blue for a surplus, a warm haze
  fading upward for a shortfall. How far off normal you are is an area now,
  and area reads at a distance where a line does not.
- **Normal for the time of year, behind the Temperature trace.** Give it
  twelve monthly highs and twelve lows (`TEMPEST_TEMP_NORMAL_HIGH` and
  `..._LOW`, in Fahrenheit) and the card shades the band between them, so
  the trace leaving the top is a day warmer than it ought to be. A band and
  not a line, because a single line would be the daily mean and every day
  crosses its own mean twice before breakfast. The figures are read as
  mid-month values and interpolated, since by the 30th of September the
  September normal is most of the way to October's — thirteen degrees away,
  here. Pressure deliberately has no such mark: what matters there is which
  way it is going and for how long, and a line near the middle would imply
  the level means something.
- **Rainfall leads with the year.** The headline is the year's total, drawn
  as a gauge filling the card, where full is a normal year where you are.
  The dashed mark is what a normal year would have delivered by today —
  above it is wet, below it is dry. Give it twelve monthly figures
  (`TEMPEST_RAIN_MONTHLY`) rather than one annual one: rain is not spread
  evenly through a year, and the mark is only honest against the real
  shape. It also counts from the day the record actually starts, so a
  station installed in May is measured against a normal May-to-now rather
  than against a whole year it was never there for. Under a fortnight of
  record it draws no gauge at all and says how far back it goes, because a
  ratio off a few days is noise and an almost empty gauge reads as a
  drought from across a room. The rate keeps its dial in the header and
  moves into the figures. Tapping the figure no longer switches units:
  rain follows the server's setting, so a stray tap on a wall display
  cannot leave it in millimetres.
- **Temperature shows its last 24 hours too.** Same trace as the Pressure
  card, from the same history, now drawn by one shared function. Pressure
  needed the shape because its number means nothing on its own; temperature
  is the reverse — everyone can read 75°F, and what the shape adds is
  whether it is on the way up or what is left of a warm afternoon. It takes
  the room the card had going spare rather than any room the figures were
  using.
- **`deploy.sh` keeps a transcript.** One line per step on the terminal,
  everything in `deploy-logs/`, and a sweep of the NAS when a step fails.
  It now also hashes the page where it landed before building, so a stale
  dashboard says whether the files never arrived or the container never
  restarted — which used to look the same from outside.
- **Pressure shows its last 24 hours.** The needle gauge said where the
  reading sat in today's range, which the figures row underneath already
  said in numbers. The trace that replaced it says how the reading got
  there, and for pressure that is the whole forecast — 1014 mb means
  nothing to anyone, but six hours of falling means a front. The history
  was already in every poll; nothing reads it until now. Fixes a stray
  pill border the gauge had picked up from the speed bars, which arrived
  with them and share a class name no longer.
- **`deploy.sh`.** The four SSH steps from the hosting section, in one
  command, ending with a check that the NAS is serving the page you just
  shipped rather than the one it already had.
- **Internet card.** Reads a self-hosted
  [Speedtest Tracker](https://speedtest-tracker.dev) instance and reports
  whether the connection is actually usable. Download and upload are the
  headline because that is what people look for, but the status word comes
  from packet loss, jitter, latency under load and failed tests — a line can
  test fast and still be unusable, and those are the numbers that say so.
  Set the instance with `--speedtest-url`; the API token goes on the settings
  page and is handled like the other two, stored `0600` and never sent to a
  browser. `--plan-down` and `--plan-up` are optional and let the card say
  what fraction of the advertised rate you are getting.
- The Pollen card's face is the card's middle spacer rather than a layer over
  the card. Floating, it had to guess how much room the layout had left, and
  on any card shorter than about 470px it guessed wrong and sat across the
  caption and the figures. As the spacer it gets exactly what is going spare,
  so it shrinks with the card instead of covering it.
- The fit pass measures width as well as height. It only ever checked whether
  a card's content was too tall, so a long word ran off the side unnoticed and
  was clipped by the card's own `overflow:hidden` — "Very high" needed 457
  pixels of a 372 pixel Pollen card on a phone, and the pressure reading
  overflowed too, both with the fit left at 1 because nothing was too tall.
  Cards that already fitted are untouched: on a desktop layout not one of them
  changes.
- **The Pollen card has a face behind it**, the way the Wind card has a tree.
  The worst of the three indices decides what it is wearing — nothing, a
  tissue, a surgical mask, a respirator, a hood — and how often it sneezes,
  from not at all at zero to every five seconds at very high. The eyes redden
  on the way up. Like the tree, the point is that the picture tells you the
  reading before the number does.
- **Speed bars on the Internet card**, one under each of download and upload,
  filling against your plan rate and coloured green at or above 80% of it,
  yellow down to 50%, red below. The thresholds are fractions rather than
  fixed rates: download and upload run on scales an order of magnitude apart,
  and a rule written for one paints the other permanently red. Set the rates
  with `--plan-down` and `--plan-up`; without them there is no ceiling to be a
  fraction of, so there is no bar.
- The Internet card's header now turns it over as well as the button in it.
  The header only: the body holds figures people read, and a card that flips
  whenever someone brushes past a touchscreen is worse than one that needs
  aiming. Dragging a card by its header still reorders it.
- On a phone the Internet card's four small figures ran into each other:
  "Under load" needed half again the width of its quarter-card cell, and the
  first cell's label and value both crossed the divider into the next. That
  figure is now "Load" — what the card's own detail side already calls it —
  and four-column rows use slightly smaller type on narrow screens. Wall
  displays are unaffected; they had the room all along.
- **The dashboard notices when it is out of date.** A page left open polls for
  data but never re-fetches itself, so a wall display went on running whatever
  HTML and CSS it started with, however many times the server was rebuilt
  beneath it — current numbers in a stale interface, looking perfectly healthy.
  The server now sends a digest of the page it would serve, and a page that no
  longer matches reloads itself. Not while a card is being dragged or the
  settings sheet is open; it waits for the next poll instead. The digest is of
  the page itself rather than the version string, because the rebuild nobody
  remembered to bump is exactly the one that strands a display.
- **The Internet card has a second side.** The button in its corner turns the
  card over to the test history: idle latency and latency under load plotted
  across the window, with the band between them — the bufferbloat — as the
  thing you actually read, plus markers for failed tests and packet loss, the
  worst figures of the window and the range of speeds behind the average. The
  results were already being fetched for the summary, so the detail costs no
  extra request. It turns itself back over after half a minute, because it
  lives on a wall.
- The card asks for a fixed number of results and used to treat them as "the
  last day". With a gap in the history that was badly wrong — a live dashboard
  reported a 2468-hour window. Results reaching further back than the window
  are now discarded, so it means what it says.
- One failed test no longer reads as **Down**. A single failure is common
  enough — a server hiccup, a restart — that calling the line down for it
  cries wolf on a wall display; three in a row is a pattern. A lone failure
  still shows as an issue, so the card reads degraded rather than saying
  nothing.

### v3.4.0
- **Three new cards.** Air quality (US AQI on a banded scale with PM2.5, PM10
  and ozone, from Open-Meteo, no key), Pollen (tree, grass and weed indices
  with the season's active allergens, from Google Pollen, key needed) and
  Station (battery voltage and charge, station and hub firmware, uptime,
  signal strength, and any sensor faults decoded from the status bitfield).
- **Weather alerts, tested at last.** The alert path had never actually run —
  the station stayed clear — so it was exercised against genuine active NWS
  alerts. A feature with null properties used to become a blank "Weather
  alert" banner and is now dropped. Extreme renders filled rather than
  outlined: at TV distance a tornado warning should not read as the same
  thing as a small-craft advisory. `?testalert` previews the banner without
  waiting for weather.
- **A favicon**, which took three attempts to satisfy every browser. Safari
  cannot decode SVG favicons, and the server was answering `/favicon.ico`
  with an empty 204 — which Safari reads as "this site's icon is blank", so
  it never fell through to the other tags. It now serves a real `.ico` with
  16, 32 and 48 pixel images.
- Footer buttons could be pushed off-screen: a `nowrap` flex item needs
  `min-width:0` before it will shrink.
- README brought back in line with the code, and a screenshot added.

### v3.3.0
- Watchdogs on both sides: the server rebuilds the hub listener if its thread
  dies, and the page reloads after sustained loss of contact or a day of
  uptime. Fixes a listener that, on dying, also stopped the forecast, backfill
  and housekeeping threads.
- Records card, and the history sweep now walks back to the station's install
  date rather than 1 January.
- No limit on how many cards you display; the grid arranges itself.
- The station serial no longer flips to the hub's when a hub status message
  arrives.



### v3.2.1
- **Weather map.** The map button in the footer (or `w`) hides the cards and
  shows live radar for the station's location, animated with the native
  [View Transitions API](https://developer.mozilla.org/docs/Web/API/View_Transitions_API)
  — no library. `Esc` closes it. The embed is only created the first time it
  is opened, and it is the one part of the dashboard that needs internet on
  the *viewing* device; everything else is served by the NAS.
- **Smoother compass.** The 193-tick strip is built once and reused instead of
  being rebuilt on every two-second render, which was the real source of the
  stutter. The spring was softened so the glide spans the gap between the
  hub's ~3 s wind packets, gust-to-gust jitter is damped before it reaches the
  dial, the strip composites on the GPU, and the speed readout eases too.
- **Cards can no longer clip their own text.** Type is now capped by card
  width as well as height, the gauge and sun arc may shrink, and a fit pass
  measures each card after layout and trims the type until the content
  genuinely clears — so a platform whose fonts run taller cannot slice a
  caption in half.

### v3.2.0
- **Forecast card replaces the lightning card**, fed by
  [Open-Meteo](https://open-meteo.com/) — free, no account, no key. It shows
  the current condition, today's high/low and precipitation chance, and a
  three-day strip; ten days are fetched so a fuller view can use them later.
  This is the **only** outbound network call the dashboard makes, it is
  optional (`--no-forecast`), it fails soft, and it sends nothing but a coarse
  latitude and longitude.
- The forecast is cached to disk and reused for its lifetime, so restarting the
  container does not cost the free API a request. A failed fetch now retries
  after 15 s and backs off, instead of blanking the card for two minutes.
- **The desktop tkinter app has been removed.** This is a hosted dashboard now;
  `tempest_core.py` and `tempest_server.py` are the whole thing.
- **The wind compass moves properly.** Graduations every 5.625° (four per
  compass point) instead of 11.25°, a critically damped spring instead of a
  linear ease, and a 99-byte `/api/wind` endpoint polled every 0.9 s so the
  dial tracks the station rather than the snapshot poll.

### v3.1.3
- The last observation is now saved beside the history and restored at
  startup, so a container restart or NAS reboot no longer blanks temperature,
  pressure and UV for up to a minute. Readings older than an hour are ignored,
  and `last_packet` is never restored — the freshness dot still reflects real
  packets only.

### v3.1.2
- **Weather Icons** vendored locally (SIL OFL 1.1) and used for the card
  headers, sunrise/sunset, moonrise/moonset, Beaufort force, and the Moon —
  the font carries the full 28-glyph lunation, so the phase shown is picked
  from the Moon's real age rather than approximated.
- **The wind compass now slides.** The tick strip spans three full turns and
  eases under a fixed centre marker, taking the shortest way around north
  (350° → 10° moves +20°, not -340°).
- Card type now scales with card height (container queries), matching the
  reference's scale — previously it scaled with viewport width and read far
  too small.
- Fixed: the Sun was pinned to the left edge of its arc (a 0–1 fraction was
  divided by 100 a second time); the footer blew up because it sits outside
  every card, where container units have no container.
- The server serves vendored assets from `web/` under an allow-list of file
  types, confined to that directory.

### v3.1.1
- **Astronomy card** now matches the reference: a Moon arc alongside the Sun
  arc, moonrise / moonset / next rise, a Moon glyph drawn from the real
  illuminated fraction, and the next new and full Moon dates. All computed
  locally (Meeus low-precision lunar theory) — still no network call.
- **Wind card** gained a tree that leans and sways with the measured wind, plus
  the hourly average direction, the hourly range, and steadiness over both
  today and the last 3 hours.
- Rainfall gained a rate dial in its header and a droplet in the RAW chip; the
  UV index gained its coloured band chip; the barometer gained quarter ticks.
- Units are no longer printed next to a "—" placeholder.

### v3.1.0
- **New: a web dashboard** — `tempest_server.py` serves the same six cards as a
  page on your LAN, for hosting on a NAS and putting on a TV. `?tv` gives a
  big-screen layout; `/api/state` exposes everything as JSON.
- **New: Docker packaging** for Synology Container Manager, with the host
  networking requirement documented (UDP broadcasts don't cross a bridge).
- Split the shared logic into `tempest_core.py`, so the desktop app and the web
  server compute identical numbers from one implementation.
- Viewer-local units and theme in the browser; per-device, not per-server.

### v3.0.0
- **Rebuilt as a six-card dashboard.** Every card is drawn on a tkinter
  `Canvas`: rounded panels, inset stat rows, a compass ribbon, a pressure
  half-dial, and a daylight arc. Type sizes scale with card height, so the
  layout holds from 1000 px wide up to a full screen.
- Visual design follows the [Halcyon WX](https://halcyonwx.com) dashboard's
  layout and colour system.
- **New data**: 24-hour min/max with timestamps, hourly and 24-hour trends,
  barometric tendency and outlook, wind run, wind steadiness, daily/monthly/
  yearly rainfall, per-strike lightning history, brightness (lux), comfort
  summary.
- **New: sun & moon**, computed locally from your latitude and longitude — no
  network call.
- **New: `--demo` mode**, `--port`, `--version`.
- Connection health indicator; stale and offline states are now visible.
- 48-hour history persisted to disk.
- Rain now has its own unit setting (it used to follow the temperature unit).
- Feels-like now applies wind chill as well as heat index.
- Temperature *differences* now convert correctly (no more adding 32 to a delta).
- Light theme; always-on-top; settings menu; keyboard shortcuts.
- Clean shutdown — the UDP socket and listener thread are closed on exit.

### v1.2.0
- Cross-platform: Windows, macOS, and Debian/Ubuntu Linux
- Bottom whitespace fixed; window position restored on launch
- Version bump to 1.2.0

### v1.1.0
- Compact layout; value and unit inline; Tempest Map hotlink

### v1.0.0
- Initial release

---

## Credits

**RainViewer** — the radar frames on the Radar card and the map page: the
past two hours in ten-minute steps, free and without a key, fetched by the
viewing browser. <https://www.rainviewer.com/api.html>

**Esri** — the dark grey map under the radar, and its place names (World
Dark Gray Canvas; sources Esri, HERE, Garmin, © OpenStreetMap
contributors). <https://www.esri.com/>


**Open-Meteo** — the forecast feed. Free for non-commercial use, no API key;
weather data licensed CC BY 4.0. <https://open-meteo.com/>


**Weather Icons** by Erik Flowers — the thermometer, barometer, wind, raindrop,
lightning, sunrise/sunset, moonrise/moonset, Beaufort-force and 28-phase Moon
glyphs. Licensed under the SIL Open Font License 1.1; the font is vendored
unmodified in `web/fonts/` with its licence in
`web/fonts/LICENSE-weather-icons.txt`, so the dashboard needs no CDN on a
private network. <https://github.com/erikflowers/weather-icons>


Visual design adapted from the [Halcyon WX](https://halcyonwx.com) dashboard —
its card layout, type scale and colour tokens. Halcyon is a separate product;
this project is not affiliated with it.

## License

MIT — see the licence header at the top of `tempest_core.py`.
