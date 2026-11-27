# AirWise — Urban Air Quality Assistant

**PromptWars Challenge 06 (Hack2skill) — v1 submission**

Live air quality for any city on Earth, plain-language health guidance, and a chat
assistant for low-emission routines and indoor air hacks. No sign-up, no API key,
no build step — a single static site.

## What it does

- **City search** — type any city; it resolves to coordinates via the Open-Meteo
  Geocoding API, with autocomplete suggestions. Quick-pick chips for Delhi, Mumbai,
  Bengaluru, Kolkata, London and Beijing, plus a "My location" button.
- **Live AQI** — current US AQI plus PM2.5, PM10, O₃, NO₂, SO₂ and CO from the
  Open-Meteo Air Quality API (CAMS / Copernicus data), colour-coded to the US EPA
  scale (Good → Hazardous).
- **Health guidance** — advice that changes with the AQI level: who should stay in,
  when to wear an N95/FFP2 mask, indoor precautions.
- **24-hour AQI forecast** — hourly bar chart for the next 24 hours.
- **Chat assistant (AirWise)** — rule-based and fully client-side: it answers from
  the live AQI plus curated guidance. Ask about workouts, masks, indoor air hacks,
  low-emission routines, or what PM2.5/AQI actually mean. Nothing is sent to any
  server; it is honest about being rule-based.
- **Offline-friendly fallback** — if the live API is unreachable, the app still runs
  on clearly-labelled realistic demo data instead of breaking.

## How to run it

Just open `index.html` in a browser, or serve it locally:

```bash
cd promptwars-challenge-06
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy it (free, static)

- **GitHub Pages:** push this folder to a repo → Settings → Pages → deploy from the
  branch. Live in ~1 minute.
- **Netlify Drop:** drag the folder onto https://app.netlify.com/drop.
- **Vercel:** `vercel` in this folder, or import the repo.

No environment variables or secrets are needed.

## Data sources

- Air quality: [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
  (CAMS / Copernicus Atmosphere Monitoring Service) — free, no key.
- Geocoding: [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) — free, no key.
- AQI bands follow the US EPA scale. Health guidance is general information,
  not medical advice.

## Tech

Single self-contained `index.html` — HTML + CSS + vanilla JavaScript, zero
dependencies, zero build step. Works in any modern browser.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (markup, styles, logic) |
| `README.md` | This file |
