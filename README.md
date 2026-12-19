# Aussie Weather v3 — calm

A calm redesign of Aussie Weather. One screen, answer first: place, big
temperature, condition and one plain sentence; today as a six-column strip;
seven days as plain rows; six quiet "right now" stats. One accent colour
(calm blue), used only for rain chance, the active tab and links. No
gradients, no temperature colours, no masthead. Air quality, moon,
visibility, yesterday and the sources note sit behind a "More detail" tap.

Six tabs — Forecast, Radar, Stations, Lightning, UV, Tides. Neutral
near-white light theme / near-black dark theme, follows the system with a
manual theme toggle. Installable PWA, works offline with the last fetched
data. State is stored in localStorage under `au_weather_state_v4`, the same
key/format as v2, so place, theme and the optional Stormglass key carry over.

v2 (the bulletin + colour-schemes design) remains live and untouched at
https://sunaheh.github.io/aussie-weather-v2/ for comparison.

## Data — measured beats modelled, and every figure says which it is

| Figure | Source | Measured / forecast / modelled |
|---|---|---|
| Current temp, feels-like, wind, humidity, rain since 9 am | Nearest BOM station via relay, if fresh (<2 h) and within 60 km | **Measured** |
| Current conditions (fallback) | ECMWF IFS via Open-Meteo | Modelled, labelled |
| Today strip + 7-day forecast, rain chance | ECMWF IFS (pinned `models=ecmwf_ifs`) via Open-Meteo | Model forecast |
| UV now | ARPANSA detector, fetched directly from the browser, if fresh (<90 min) and within 150 km | **Measured** |
| UV now (fallback), peak, protection window, hourly curve | Open-Meteo UV | Modelled, labelled |
| Air quality | Open-Meteo / CAMS European AQI | Modelled — **not** the Australian AQI, labelled as such |
| Tides, swell, water temp | Open-Meteo marine sea-level model | Modelled, labelled |
| Tides (optional key) | Stormglass harbour-station extremes | Official-station predictions |
| Radar | RainViewer observed composite tiles (past 2 hrs, animated) | Observed |
| Lightning | Blitzortung community network embed | Observed (community) |
| Yesterday, visibility | ECMWF IFS | Modelled, labelled |
| Moon | Computed from date | Computed |

No BOM warnings banner (removed at the owner's request in v2). No dependence
on BOM's undocumented legacy app API or any CORS proxy. BOM's ACCESS-G feed
on Open-Meteo has been stale since 2025-06-26 and is deliberately not used;
ECMWF IFS is pinned explicitly instead of Open-Meteo's opaque "best match"
blend. ECMWF does not publish UV, so UV forecast figures come from
Open-Meteo's UV variables and are labelled modelled.

## Shared relay (no workflow of its own)

Measured BOM station observations can't be fetched from a browser (anonymous
FTP, no CORS), so v2's relay republishes them as `data/relay.json` about
every 10 minutes. **v3 has no relay or workflow of its own** — it reads v2's
feed same-origin at `../aussie-weather-v2/data/relay.json`, falling back to
its own placeholder `data/relay.json`. The app staleness-checks everything
before calling it measured, and works fully without the relay — it just
labels current conditions modelled. Measured UV is fetched directly from
ARPANSA in the browser, because GitHub's US runners time out reaching it.

## Deploy

GitHub Pages, deploy from branch `main`, root `/`, as its own repository
(e.g. `aussie-weather-v3`) alongside v2 so the shared relay path resolves.
Upload the contents of this folder: `index.html`, `manifest.webmanifest`,
`service-worker.js`, `README.md`, `icons/`, `data/relay.json`. No build step,
no API keys required. The optional Stormglass key is entered in the app's
settings and stored only in the device's localStorage.

## Known limits

- Forecast is a model (ECMWF), not BOM's human-edited town forecast.
- Measured current conditions need a BOM station within 60 km reporting
  within the last 2 hours; remote locations will usually show modelled
  figures, labelled.
- ARPANSA UV detectors are in major cities only; beyond 150 km the app shows
  modelled UV.
- Air quality is the modelled European AQI.
- Modelled tide heights are relative to mean sea level, not a chart datum.
  Not for navigation.
- RainViewer free tiles cap at zoom 7 (the map zooms further, tiles upscale)
  and there are no forecast/nowcast frames on the free tier — frames shown
  are observed only and labelled with their time.
- Relay freshness depends on v2's relay trigger; staleness labelling covers
  any lag.
