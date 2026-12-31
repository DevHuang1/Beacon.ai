# Beacon.ai — Disaster Escape Assistant

Real-time disaster escape planning and emergency response app with live maps, shelter tracking, weather alerts, wildfire/flood monitoring, and AI-assisted evacuation route planning.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logo=groq&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white)
![NASA FIRMS](https://img.shields.io/badge/NASA%20FIRMS-DD0031?style=for-the-badge&logo=nasa&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

---

## Table of Contents

1. [How the App Works](#how-the-app-works)
2. [Feature Modules](#feature-modules)
3. [Supporting Systems](#supporting-systems)
4. [Tech Stack](#tech-stack)
5. [Getting Started](#getting-started)
6. [Project Structure](#project-structure)
7. [Deployment](#deployment)
8. [License & Compliance](#license--compliance)

---

## How the App Works

Beacon.ai is a single-page Next.js application organized around a module-based "command center" layout. Every screen is a self-contained React module that subscribes to shared global context and fetches live hazard data through a thin, cached API layer.

### Application Shell (`pages/_app.jsx`, `pages/index.jsx`)

The app bootstraps through a layered provider stack that each feature module depends on:

| Provider | Purpose |
|---|---|
| `ThemeProvider` | Manages light/dark mode and re-renders the tree when the theme flips so shared color singletons stay consistent. |
| `AuthProvider` | Supabase authentication; `AuthGuard` blocks access to the app until a session exists and redirects to `/auth`. |
| `LocationProvider` | Acquires the user's GPS position (browser Geolocation API) with graceful fallback to a default region, and exposes live coordinates to every module. |
| `SWRConfig` | Global SWR (stale-while-revalidate) configuration backed by a `localStorage` cache so data paints instantly on refresh and revalidates in the background. |

The main layout (`pages/index.jsx`) renders a `TopBar` (branding, GPS status, live alert count, user menu), a `StatusRibbon` (contextual status text per module), a collapsible `SideNav` (module navigation + SOS share), the active module in the main content area, an `AlertDrawer`, and an `EmergencyAlertListener` for push-style emergency notifications. The shell is fully responsive: the side navigation collapses into a mobile drawer.

### Data Layer (`lib/api.js`, `lib/swr.js`, `lib/services/`)

- **`lib/api.js`** — a typed API client with a 20-second timeout and in-flight request deduplication, so concurrent callers (e.g., the Escape tab and Shelter Finder both querying shelters) share a single HTTP request instead of saturating the connection pool.
- **`lib/swr.js`** — hook wrappers (`useShelters`, `useWeatherNow`, `useWeatherAlerts`, `useHotspots`, `useEarthquakes`) that expose loading/error states and automatic revalidation, with a `localStorage`-backed SWR provider for offline-ish instant paint.
- **`lib/services/shelterService.js`** — manages GPS acquisition, shelter queries, AI-driven shelter assessment, and GeoJSON conversion. Reads user preferences (default search radius, default location) from `localStorage`.
- **`lib/services/routeService.js`** — computes evacuation routes, converts polyline geometry into GeoJSON, and ranks multiple routes by **safety score** (fraction of route coordinates that pass through hazard zones) before falling back to fastest time.
- **`lib/services/firmsService.js`** — NASA FIRMS wildfire hotspot client.

---

## Feature Modules

### Disaster Escape Assistant (`screens/EscapeAssistant.jsx`)

The primary emergency module. It combines four live data streams:

1. **Shelters** — from OpenStreetMap via the Overpass API, validated client-side with the Haversine formula and filtered to a user-defined radius.
2. **Weather** — current conditions from the NWS through `/api/weather`.
3. **Alerts** — NWS weather alerts, ranked by severity (`Extreme > Severe > Moderate > Minor`); the highest-severity alert renders as a prominent "ACTIVE EMERGENCY ALERT" banner.
4. **Wildfire hotspots** — NASA FIRMS thermal detections overlaid on the map.

Selecting a shelter triggers `handleNavigate`, which calls the routing API and renders the evacuation route as a GeoJSON polyline on the Leaflet map with start/end markers, distance, estimated duration, and full turn-by-turn directions in a side panel.

### Emergency Shelter Finder (`screens/ShelterFinder.jsx`)

A dedicated shelter browser with:

- **Search & filter** — query by name/street/facility, and filter by amenities (Pets welcome, ADA access, Medical, Family rooms, Hot Meals, Charging Stations).
- **Dynamic radius** — 3/5/10/25 miles or unlimited, with a validation banner showing exactly how many shelters were kept vs. filtered out.
- **AI Auto-Find** — calls `shelterService.findSheltersWithAI`, which acquires GPS, fetches nearby shelters, and sends a prompt to the Groq/Gemini advisor to recommend the single best shelter with brief actionable safety steps.
- **Routing** — computes an evacuation route to the selected shelter, presents multiple alternatives (Fastest + Alt routes) as toggleable GeoJSON layers, and can deep-link to Google Maps directions.
- **Map layers** — toggles for radar, weather alerts, and storm cells on the interactive map.

### Safe Route Planner (`lib/services/routeService.js`, `screens/SafeRoutePlanner.jsx`)

Extends OSRM-based routing with hazard awareness. `pickSafestRoute` scores every returned route by computing what fraction of its coordinates fall inside known danger circles (floods, fire, etc.). Routes are ranked so that safe routes (≥80% clear) always beat unsafe ones, and among safe routes the fastest wins. The best route is converted to GeoJSON and drawn with distinct styling (dashed, translucent for alternatives).

### Family Tracking (`screens/FamilyTracking.jsx`, `screens/FamilyMapMarkers.jsx`)

Lets users and their family share live locations. Coordinates are stored via the Supabase-backed profile API (`/api/profiles/*`) and rendered as map markers. Combined with the emergency alert flow, a family member can send an SOS with their live location pinned on the map.

### Smart Flood Monitoring (`screens/FloodMonitoring.jsx`)

- Pulls USGS river gauge readings and flood advisories via `/api/water` and `/api/flood-alerts`, colored by severity (`high`/`moderate`/`low`).
- Toggling **Satellite** mode fetches a satellite scene and runs it through the GeoAI `/water/detect` endpoint to compute the water percentage and render a flood-extent polygon overlay with derived risk zones and stats.

### Wildfire Risk Tracker (`screens/WildfireRisk.jsx`)

- Shows live NASA FIRMS thermal hotspots and current fire weather conditions (wind, temperature) around the user.
- **Burn scar** mode fetches a satellite image and runs SAM-based segmentation (`/api/geoai/segment`) to highlight burned areas as an overlay on the map.

### Earthquake Monitor (`screens/EarthquakeInfo.jsx`)

- Lists recent USGS seismic events (filterable by minimum magnitude, within a radius of the user).
- **Damage** mode runs satellite **change detection** (`/api/geoai/change`) to compare before/after imagery and classify damage by type (new construction, deforestation, flooding) with color-coded map markers.

### Weather Radar & Alerts (`screens/WeatherAlerts.jsx`)

- Renders the NWS 7-day forecast, current conditions, and severe-weather alerts for the user's coordinates.
- Includes a location search (Nominatim geocoding) to view weather elsewhere, notification preference toggles, and a map overlay of active weather alert polygons via `WeatherAlertMapOverlay`.

### Profile & Settings (`screens/Profile.jsx`)

Persists user preferences in `localStorage` (default shelter radius, default location) and exposes them to `shelterService` so all modules honor the user's chosen defaults. Also manages family members for the Family Tracking module.

---

## Supporting Systems

### Alert Center (`components/Navigation.jsx` → `AlertDrawer`)

A consolidated drawer that merges two alert sources:

- **Emergency alerts** — unacknowledged family/emergency alerts from `/api/profiles/alert`, marked with severity tone.
- **Weather alerts** — live NWS alerts for the user's area.

The `TopBar` badge polls `/api/profiles/alert` every 10 seconds for the unacknowledged count. Alerts are acknowledged through the profile API, which triggers an email notification via Resend (`lib/sendEmergencyEmail.js`).

### Emergency Alert Listener (`components/EmergencyAlertListener.jsx`)

A background component that listens for incoming emergency notifications and surfaces them even when the user is viewing another module, driving the acknowledgement + email workflow.

### Map Framework (`components/MapFrame.jsx`, `components/MapFrameWrapper.jsx`)

A Leaflet/react-leaflet wrapper that provides the shared map canvas, dark-mode tile switching, and a GeoJSON layer pipeline. Feature overlays (`EscapeMapOverlay`, `WildfireHotspotOverlay`, `WeatherAlertMapOverlay`, `QuakeMapMarkers`, `FamilyMapMarkers`) plug into it as children.

### GeoAI Service (`geoai-service/main.py`)

A separate Python FastAPI microservice that powers the satellite intelligence endpoints, proxied through `/api/geoai/*`:

| Endpoint | Purpose |
|---|---|
| `/water/detect` | Detect flood extent from a satellite image (used by Flood Monitoring). |
| `/segment` | SAM-based semantic segmentation to highlight burn scars / land cover (used by Wildfire Risk). |
| `/change` | Before/after damage assessment for earthquake response. |
| `/detect` | Object detection (buildings, roads, vehicles). |
| `/classify` | Land-cover classification. |

It degrades gracefully: if optional geospatial libraries (segment-geospatial, torchgeo, rasterio) are unavailable, it falls back to lighter-weight quantized analysis.

---

## Tech Stack

- **Frontend**: Next.js 16, React 18, Leaflet / react-leaflet, SWR
- **Backend**: Next.js API routes (Node) + Python FastAPI GeoAI microservice
- **AI/ML**: Groq SDK, Google GenAI (Gemini), SAM-Geo segmentation
- **Data**: Supabase (auth + profiles + alerts), NASA FIRMS, USGS (earthquakes + river gauges), NWS (weather + alerts), OpenStreetMap Overpass API (shelters), Nominatim (geocoding)
- **Notifications**: Resend (email)
- **Icons**: lucide-react

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy the environment template and fill in your keys:
   ```bash
   cp .env.example .env.local
   ```
3. Start the GeoAI backend:
   ```bash
   cd geoai-service
   pip install -r requirements.txt
   python3 -m uvicorn main:app --port 8001
   ```
4. Run the app:
   ```bash
   npm run dev
   ```
5. The dev server automatically selects a free port when `3000` is in use; open the URL printed in the console (usually http://localhost:3000).

See [SETUP.md](SETUP.md) for detailed setup instructions and an API-key walkthrough.

## Project Structure

```
pages/           Next.js pages and API routes
screens/         Feature screens (Escape, Shelter, Weather, Flood, Wildfire, Quake, Family)
components/      Shared UI and map overlay components
lib/             Contexts, API clients, services, and utilities
lib/services/    Domain services (shelters, routes, FIRMS)
geoai-service/   Python FastAPI backend for satellite analysis
data/            Local module metadata
```

## Deployment

Deployable on Railway (`railway.json`) with the Node backend and the Python GeoAI service bound to `$PORT`. The Next.js server binds to `$PORT` on `0.0.0.0` for health checks, and the `geoai-service` runs as a separate service proxied through the API routes.

## License & Compliance

- **[LICENSE](LICENSE)** — Beacon.ai is released under the [MIT License](LICENSE).
- **[THIRD_PARTY.md](THIRD_PARTY.md)** — data source attributions, license terms, and per-provider compliance status (NASA GIBS/FIRMS, NWS, USGS, GDACS, OpenStreetMap, OSRM, Iowa Mesonet, Groq, Supabase, Resend).
- **[PRIVACY_POLICY.md](PRIVACY_POLICY.md)** — draft privacy policy describing what personal data is collected, how it is shared, and where it is stored.
- **[COMPLIANCE.md](COMPLIANCE.md)** — actionable checklist for licenses, terms of use, data protection, and IP compliance (including the OSRM production requirement).
