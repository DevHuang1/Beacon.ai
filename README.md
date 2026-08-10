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
