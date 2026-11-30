# Urban Policy Decision Engine

A decision-support dashboard for urban air quality. It pulls live pollution and weather readings for three sectors of Delhi NCR, works out the likely pollution source, recommends an intervention policy, and lets you simulate how much that policy would cut PM2.5 before anyone commits to it.

**Live API:** https://urban-policy-decision-engine.onrender.com (interactive docs at `/docs`)

---

## What it does

- **Live monitoring:** PM2.5, PM10, NO2, CO and wind speed for three Delhi NCR sectors, refreshed in the background.
- **Source detection:** classifies the likely cause of pollution (dust and construction, vehicle emissions, industrial, mixed) from the PM10/PM2.5 ratio, the traffic index and the sector type.
- **Policy recommendation:** a rule-based engine picks an intervention (truck entry ban, odd-even scheme, construction halt, health advisory, and so on) with a priority level and an expected duration.
- **What-if simulation:** estimates PM2.5 after a policy as a best / expected / worst range, adjusted for wind and time of day, with a confidence label.
- **Dashboard:** sector map, live metrics, PM2.5 / PM10 / NO2 / CO trend chart, and policy card with a simulate button. Auto-refreshes every 10 seconds.

## Monitored sectors

| ID | Sector | Character |
|----|--------|-----------|
| 1 | South Delhi Commercial | Commercial, high traffic |
| 2 | Gurgaon Industrial Hub | Industrial |
| 3 | Noida Residential Sector | Residential |

## Architecture

```
 WAQI API (air quality)        Open-Meteo API (wind)
          \                         /
           v                       v
   +-------------------------------------+
   |  FastAPI backend (backend/main.py)  |
   |  - background thread, 60 s refresh  |
   |  - in-memory sector cache           |
   |  - source detection                 |
   |  - policy rules + simulation        |
   +-------------------------------------+
                    |  REST (JSON)
                    v
   +-------------------------------------+
   |  React dashboard (frontend/)        |
   |  - polls every 10 s                 |
   |  - Leaflet map, Recharts trends     |
   +-------------------------------------+
```

**Why a background thread and an in-memory cache?** The external APIs are slow and rate-limited. Refreshing them on a fixed schedule means every dashboard request is served instantly from memory, and many users don't multiply the upstream API calls.

## Tech stack

| Layer | Tools |
|-------|-------|
| Backend | Python, FastAPI, Uvicorn, Pydantic v2, httpx |
| Frontend | React 18, Axios, Leaflet, Recharts |
| Data sources | [WAQI](https://aqicn.org/api/) (PM2.5, PM10, NO2, CO), [Open-Meteo](https://open-meteo.com/) (wind speed) |

## How the engine works

**1. Traffic index.** There is no direct traffic feed, so traffic is approximated from vehicle-related pollutants: `0.6 * (NO2 / 150) + 0.4 * (CO / 80)`, each capped at 1. If NO2 and CO are not available, it falls back to a time-of-day simulation (rush-hour and night multipliers on a per-sector baseline).

**2. Source detection.** The PM10 / PM2.5 ratio separates coarse particles (dust, construction) from fine particles (combustion, traffic). It is combined with the traffic index and the sector type to label the likely cause.

**3. Policy rules.** Rules are checked in priority order, and the first match wins:

1. Critical PM2.5 + heavy traffic + low wind: industrial control or truck entry ban
2. Severe dust (high PM10 and ratio): construction halt and street washing
3. High PM2.5 from traffic: peak-hour restrictions, odd-even scheme or emission enforcement, depending on sector
4. Moderate PM2.5 with poor wind: public transport incentive
5. Dust with low traffic: enhanced street cleaning
6. Hazardous or very unhealthy levels with no better match: health advisory (masks, limit outdoor activity)

**4. Simulation.** Each policy has a (min, typical, max) effectiveness range. The estimate is:

```
reduction = effectiveness_range * meteorological_factor * source_match
```

- `meteorological_factor` combines a wind-speed dispersion factor with a day/night mixing factor. Calm wind and night-time inversion lower the expected effect.
- `source_match` measures how well the policy targets the actual dominant source (for example, a traffic policy scores higher when the traffic index is high).
- The response returns the expected value, a best/worst range, and a confidence label.

## API reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Service info |
| GET | `/sectors` | Current readings for all sectors |
| GET | `/sector/{sector_id}/status` | Detailed readings, severity, detected pollution cause, data source |
| GET | `/sector/{sector_id}/policy` | Recommended policy (or "acceptable") |
| POST | `/simulate?sector_id=1&policy_name=...` | Simulated PM2.5 after applying a policy |
| GET | `/api/status` | Per-sector data source and last update time |

Example:

```bash
curl https://urban-policy-decision-engine.onrender.com/sector/2/status
```

## Project structure

```
Urban-Policy-Decision-Engine/
├── backend/
│   ├── main.py            # API, data fetching, policy engine, simulation
│   ├── requirements.txt
│   └── .env.example       # WAQI_TOKEN placeholder
└── frontend/
    ├── public/
    └── src/
        ├── App.js         # state, polling, API calls
        └── components/    # SectorList, SectorDetail, SectorMap, TrendChart, PolicyCard
```

## Running locally

**Prerequisites:** Python 3.10+, Node.js 18+, and a free WAQI token from https://aqicn.org/data-platform/token/ (optional, see below).

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt httpx
export WAQI_TOKEN=your_token_here # Windows PowerShell: $env:WAQI_TOKEN="your_token_here"
python main.py
```

The API runs at http://localhost:8000 and docs at http://localhost:8000/docs.

Without a token the API still starts. It cannot fetch live air quality, so readings fall back to cached values with small random variation, and `data_source` shows `cached` instead of `waqi_live`.

### Frontend

```bash
cd frontend
npm install
npm start
```

The dashboard opens at http://localhost:3000. It currently points to the hosted API. To use your local backend, change `API_BASE` in `frontend/src/App.js` to `http://localhost:8000`.

## Known limitations

- **Simulated fallbacks.** When live data is unavailable, values come from cached readings with random variation, and traffic can be simulated. The `data_source` field shows which one is active.
- **Traffic is a proxy.** The traffic index is inferred from NO2 and CO, not measured from road sensors.
- **Policy effectiveness is an estimate.** The ranges are literature-informed assumptions for planning and comparison, not validated forecasts.
- **In-memory state.** Readings are not stored, so there is no history beyond the 20 points the dashboard keeps in the browser.
- **Three sectors only.** Sectors are hard-coded in `SECTORS_CONFIG`.

## Future work

- Store readings in PostgreSQL for historical trends
- Calibrate policy effectiveness against historical data
- Add more sectors and a configurable sector list
- Forecast PM2.5 over the next few hours
- Authentication and role-based access for decision-makers

## Data sources

- [World Air Quality Index (WAQI)](https://aqicn.org/api/) for PM2.5, PM10, NO2 and CO
- [Open-Meteo](https://open-meteo.com/) for wind speed
