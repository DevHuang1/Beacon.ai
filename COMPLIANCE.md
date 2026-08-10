# Compliance Checklist

Checklist for keeping Beacon.ai aligned with data licenses, permissions, terms
of use, data protection requirements, and intellectual property rights.

> **Legal note.** This is an engineering checklist, not legal advice. Review
> with counsel before launch, especially for commercial or public deployment.

## Data provider terms

- [ ] **OSRM** — replace the demo server for production: self-host OSRM or use a
      licensed provider and set `OSRM_BASE` (see [SETUP.md](SETUP.md) §4).
- [ ] **Open-Meteo** — confirm commercial terms if the app is monetized, or
      remove the NWS fallback (`pages/api/weather.js`).
- [ ] **OSM tiles** — migrate to a permitted tile provider if load exceeds the
      public tile server's usage policy.
- [ ] **Overpass / Nominatim** — keep caching and the `User-Agent`; self-host or
      use a provider if traffic grows.
- [ ] **FIRMS API key** — keep it server-side only (`process.env.FIRMS_API_KEY`).

## Intellectual property & attribution

- [ ] Include a copy of this project's `LICENSE` (MIT) in any distribution.
- [ ] Keep third-party notices accurate — update `THIRD_PARTY.md` whenever a
      dependency, dataset, or provider changes.
- [ ] Preserve Leaflet's BSD-2-Clause notice for the bundled marker images.
- [ ] Add a CI license report (e.g., `license-checker` for npm,
      `pip-licenses` for Python) and review output.
- [ ] If `segment-geospatial` (SAM) is enabled, document the SAM model-weight
      license (`geoai-service/main.py`).

## Data protection (GDPR / UK GDPR)

- [ ] Publish [PRIVACY_POLICY.md](PRIVACY_POLICY.md) at a public URL and link it
      in the app.
- [ ] Add an explicit **consent toggle** before sending location/context to the
      AI advisor (Groq) — `pages/api/advisor.js`, `lib/services/shelterService.js`.
- [ ] Sign DPAs with **Supabase**, **Resend**, and **Groq**.
- [ ] Add a **"Delete my data"** flow and define retention periods.
- [ ] Complete a **DPIA** if family live-location sharing is offered in the EU/UK.
- [ ] Ensure GPS is only requested after browser permission (already the case).

## Secrets & operational hygiene

- [ ] Confirm `.env.local` and `accounts.txt` are never committed
      (already in `.gitignore`; verify with `git ls-files`).
- [ ] Remove `accounts.txt` demo credentials and rotate any real credentials
      before any public deployment.
- [ ] Use platform secrets for `FIRMS_API_KEY`, `GROQ_API_KEY`, `RESEND_API_KEY`,
      and Supabase credentials (no key in client code).

## Review cadence

- [ ] Re-review provider terms quarterly (terms change).
- [ ] Re-run the license report on every dependency update.
- [ ] Update this checklist and `THIRD_PARTY.md` alongside any new data source.
