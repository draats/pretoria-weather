# Project & Chat Handoff Brief

## Goal
Host the standalone Pretoria weather dashboard and compact 4×2 Android widget on a public **GitHub Pages** site, then connect the live HTTPS widget URL to **AnyWidget** on Android.

## Current State & Decisions Made
- **Target location & timezone:** Locked by default to Hatfield, Pretoria (`-25.7487, 28.2380`), timezone `Africa/Johannesburg` (SAST).
- **API & privacy:** Free **Open-Meteo API** (`https://api.open-meteo.com/v1/forecast`, no API key required) — safe to host in a public GitHub repository.
- **Model comparison:** Queries `ecmwf_ifs` (automatic fallback to `ecmwf_ifs025`) in parallel with `gfs_seamless` (NOAA GFS) to surface agreement vs. storm-risk splits.
- **Hosting choice:** Public **GitHub Pages** (`main` branch, `/ (root)` folder, **Enforce HTTPS** checked) instead of unclaimed Netlify Drop. GitHub Free requires public repos for Pages.
- **Android widget app:** **AnyWidget: Live Website Widget** (Google Play; free plan supports unlimited widgets, 30 min–24 hr refresh, **Wide 4×2** size).
- **Completed deliverables:** Both standalone single-file HTML/JS apps are built with zero external dependencies.

## Key Artifacts, Code & Data
- `hatfield-weather.html` → **rename to `index.html`**: *"Pretoria Weather — Model Consensus"*. Batch multi-location Open-Meteo fetching, 24h/48h/72h SAST alignment, pinned Hatfield card, live Open-Meteo Geocoding API search (`countryCode=ZA`), 11 Pretoria/Centurion presets, custom `"lat, lon"` input, storm snapshot table, consensus banner, interactive SVG temperature & rain charts (`mm` / `%` toggle), filterable hourly table, light/dark mode.
- `widget.html`: Compact 4×2 Android snapshot widget. Reads `localStorage` cache first (prevents blank screenshots), parallel model fetch, amber stale dot on refresh failure, 6-hour dual-bar rain strip, WMO inline SVG icon, Δ°C chip.
  - Query params: `?frame=1` (full-bleed `100vw × 100vh` mode), `lat`, `lon`, `name`, `theme` (`dark` | `amoled` | `light` | `sky`).
  - Example: `?lat=-25.7487&lon=28.2380&name=Hatfield&theme=amoled&frame=1`
- Target GitHub Pages URLs (never use `github.com/.../blob/...`):
  - Dashboard: `https://YOUR-USERNAME.github.io/pretoria-weather/`
  - Widget: `https://YOUR-USERNAME.github.io/pretoria-weather/widget.html?frame=1`

## Open Issues & Blockers
- Files are not yet committed or pushed to GitHub; repo/username not yet configured.
- Not yet verified live inside AnyWidget (may need extra load time enabled if screenshots fire before Open-Meteo responds).
- Optional follow-on: add a PWA `manifest.json` + service worker to `index.html` for full-screen Android home-screen installation.

## Immediate Next Step
Confirm `index.html` (renamed from `hatfield-weather.html`) and `widget.html` are inside the local `pretoria-weather/` workspace folder, initialize Git, create the public GitHub repository, push both files to `main`, enable GitHub Pages (`Deploy from a branch` → `main` / `/ (root)` + **Enforce HTTPS**), and verify `widget.html?frame=1` renders cleanly on mobile before configuring AnyWidget.