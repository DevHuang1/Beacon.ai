# Beacon.ai — Disaster Escape Assistant

Real-time disaster escape planning and emergency response app with live maps, shelter tracking, weather alerts, wildfire/flood monitoring, and AI-assisted evacuation route planning.

## Features

- **Escape Assistant** — plan an escape route to the nearest shelter with map navigation
- **Shelter Finder** — real emergency shelters fetched live from OpenStreetMap (Overpass API)
- **Weather Alerts** — live NWS forecasts and alerts for your area
- **Wildfire Risk** — live NASA FIRMS hotspots with AI burn-scar satellite segmentation
- **Flood Monitoring** — USGS river gauges with satellite flood-extent overlay
- **Earthquake Info** — recent USGS events with satellite before/after damage assessment
- **Family Tracking** — share your location with family and see theirs on the map
- **Safe Route Planner** — disaster-aware auto-rerouting
- **Dark mode** — full theme toggle with map tile switching
- **Emergency alerts** — acknowledgement flow with email notifications (Resend)

## Tech Stack

- **Frontend**: Next.js 16, React 18, Leaflet / react-leaflet
- **Backend**: Next.js API routes + Python FastAPI GeoAI service
- **AI/ML**: Groq SDK, Google GenAI (Gemini)
- **Data**: Supabase (auth + database), NASA FIRMS, USGS, NWS, OpenStreetMap Overpass API
- **Notifications**: Resend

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
5. Open http://localhost:3000

See [SETUP.md](SETUP.md) for detailed setup instructions and an API-key walkthrough.

## Project Structure

```
pages/           Next.js pages and API routes
screens/         Feature screens (Escape, Shelter, Weather, Flood, Wildfire, Quake, Family)
components/      Shared UI and map overlay components
lib/             Contexts, API clients, and utilities
geoai-service/   Python FastAPI backend for satellite analysis
```

## Deployment

Deployable on Railway (`railway.json`) with the Node backend and the Python GeoAI service bound to `$PORT`.
