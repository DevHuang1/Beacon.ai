# Third-Party Notices & Data Source Attributions

This document records every external data provider, API, and bundled asset used
by Beacon.ai, along with the license/permission terms that apply and how the
project complies with them.

> **Legal note.** This is an engineering record, not legal advice. Terms change;
> verify against each provider's current published terms before commercial use.

---

## 1. Data Providers & APIs

| # | Source | Used in | Data | Applicable terms | Compliance status |
|---|--------|---------|------|------------------|-------------------|
| 1 | **NASA GIBS WMS** (`gibs.earthdata.nasa.gov`) | `pages/api/satellite.js` | MODIS true-color satellite imagery | NASA data is public domain; no API key required; attribution recommended | ✅ Compliant |
| 2 | **NASA FIRMS** (`firms.modaps.eosdis.nasa.gov`) | `pages/api/wildfire.js` | Active fire/thermal hotspot detections | Free registration for an API key; data is open/public domain; attribution to NASA FIRMS required | ✅ Compliant (key in `FIRMS_API_KEY`) |
| 3 | **NWS API** (`api.weather.gov`) | `pages/api/weather.js` | Forecasts, current conditions, active alerts | U.S. government work (public domain); a descriptive `User-Agent` is required; rate limits apply (~500 req/min) | ✅ Compliant (User-Agent set) |
| 4 | **Open-Meteo** (fallback) | `pages/api/weather.js` | Global weather when NWS is unavailable | Free tier is **non-commercial only** and requires attribution; commercial use requires a paid plan | ⚠️ Verify before commercial use |
| 5 | **USGS NWIS** (`waterservices.usgs.gov`) | `pages/api/water.js` | River gauge levels & discharge | U.S. government work (public domain); no attribution required | ✅ Compliant |
| 6 | **USGS Earthquakes** (`earthquake.usgs.gov`) | `pages/api/earthquake.js` | Seismic event feed | U.S. government work (public domain) | ✅ Compliant |
| 7 | **GDACS RSS** (`gdacs.org/xml/rss_24h.xml`) | `pages/api/flood-alerts.js` | Global flood/disaster alerts | Open data; attribution to GDACS recommended | ✅ Compliant |
| 8 | **OpenStreetMap tiles** (`tile.openstreetmap.org`) | `components/MapFrame.jsx` | Base map tiles | ODbL; visible attribution required; tile usage policy restricts heavy/commercial load | ✅ Attribution shown; ⚠️ use a provider for heavy production use |
| 9 | **OSM Overpass API** (public mirrors) | `pages/api/shelters.js` | Shelter/facility POIs | ODbL; fair-use terms on public instances (rate limits); response caching required | ✅ Compliant (cached, User-Agent set) |
| 10 | **OSM Nominatim** | `pages/api/weather.js` | Reverse geocoding | Usage policy: valid `User-Agent`/`Referer`; ≤1 req/s; self-host or use a provider for heavy use | ✅ Compliant (low volume) |
| 11 | **OSRM public server** (`router.project-osrm.org`) | `pages/api/route.js` | Evacuation routing | Demo/development server only — **not for production or commercial use**; self-host OSRM or use a licensed provider for production | ⚠️ Production blocker — see `OSRM_BASE` below |
| 12 | **Iowa Environmental Mesonet NEXRAD** (`mesonet.agron.iastate.edu`) | `components/WeatherAlertMapOverlay.jsx` | Radar tiles | Free tile service; attribution required; reasonable use expected | ✅ Attribution shown |

## 2. AI / ML Services

| Source | Used in | Notes |
|--------|---------|-------|
| **Groq API** | `pages/api/advisor.js`, `lib/services/shelterService.js` | Keyed service; subject to Groq's Terms of Service. User prompt includes approximate coordinates + shelter context — see [PRIVACY_POLICY.md](PRIVACY_POLICY.md). |
| **Google GenAI (Gemini)** | dependency in `package.json` | Listed in the stack; currently **not invoked anywhere in the codebase**. If enabled, apply Google's Generative AI terms and data-handling rules. |

## 3. Libraries & Bundled Assets

| Asset | License | Notes |
|-------|---------|-------|
| `public/images/marker-icon*.png`, `marker-shadow.png` | BSD-2-Clause (Leaflet default markers) | Keep Leaflet's license notice in any redistribution |
| Leaflet / react-leaflet | BSD-2-Clause / ISC | `package.json` |
| segment-geospatial (SAM-Geo) | MIT | Optional; downloads Meta's SAM model weights under the **SAM checkpoint license** (research permitted) |
| torchgeo | MIT | Optional |
| rasterio / geopandas / shapely / numpy / Pillow | BSD / MIT | `requirements.txt` |

## 4. Runtime Providers

| Source | Used in | Notes |
|--------|---------|-------|
| Supabase | Auth, profiles, family locations, alerts | Store in the EU/US region per your deployment; sign Supabase's DPA. See [PRIVACY_POLICY.md](PRIVACY_POLICY.md). |
| Resend | `lib/sendEmergencyEmail.js` | Email delivery for alerts; standard processor agreement applies. |
| Railway | Hosting | `railway.json` |

## 5. Required Attributions (visible in the UI)

- OpenStreetMap © contributors — present in `components/MapFrame.jsx`.
- NOAA NEXRAD / Iowa Environmental Mesonet — present in `components/WeatherAlertMapOverlay.jsx`.
- NASA MODIS / NASA FIRMS / USGS NWIS / GDACS — credited in screen subtitles/status text (`FloodMonitoring.jsx`, `WildfireRisk.jsx`, `EarthquakeInfo.jsx`).

## 6. Known Open Items

- Replace the **OSRM demo server** with a self-hosted OSRM instance or a licensed
  routing provider before production. Set `OSRM_BASE` (see [SETUP.md](SETUP.md)).
- Confirm **Open-Meteo** commercial terms if the app is monetized, or remove the fallback.
- Review **SAM model weights** license if `segment-geospatial` is enabled in `geoai-service`.
- Add a consolidated open-source license report to CI (e.g., `license-checker` / `pip-licenses`).
