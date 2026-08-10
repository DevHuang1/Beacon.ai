# Privacy Policy

> **Status: draft.** This policy describes how Beacon.ai actually handles data
> today (based on the code) and must be reviewed by a lawyer and published at a
> public URL before launch.

_Effective date: August 10, 2026 · Operator: Beacon.ai · Contact: ryanthuta77@gmail.com_

## 1. What we collect

| Data | How it's collected | Why |
|------|--------------------|-----|
| **Precise GPS location** | Browser Geolocation API (`lib/LocationContext.jsx`, `lib/services/shelterService.js`) — only after you grant browser permission | Show you nearby shelters, hazards, routes, weather |
| **Family member profiles** (name, email, live location) | You enter them in Family Tracking (`pages/api/profiles/*`) | Share locations and send emergency SOS to family |
| **Emergency alerts** (sender, recipient, status) | App usage (`pages/api/profiles/alert`) | Deliver and acknowledge emergency notifications |
| **Email address (recipient)** | Profile setup | Send alert emails via Resend (`lib/sendEmergencyEmail.js`) |
| **Preferences** (default search radius, default location) | `localStorage` on your device | Remember your settings |
| **Cached API data** (weather, shelters, etc.) | `localStorage` (SWR provider) | Paint data instantly on refresh |

## 2. How your location is shared with third parties

To provide real-time hazard data, your approximate coordinates are sent to the
services listed in [THIRD_PARTY.md](THIRD_PARTY.md): NASA GIBS/FIRMS, NWS,
Open-Meteo, USGS, GDACS, OpenStreetMap (tiles, Overpass, Nominatim), OSRM, and
the Iowa Mesonet. Your IP address is also visible to those services in
accordance with their own policies.

The **AI advisor** (`pages/api/advisor.js`) sends your prompt together with your
coordinates and nearby shelter context to **Groq**. Do not opt in unless you
have consent to share this with a third-party AI provider.

## 3. Where data is stored

- **Supabase** — authentication, profiles, family locations, alerts. Your
  account/location data lives on Supabase's infrastructure (region depends on
  your project config). Supabase acts as a data processor.
- **Resend** — alert email content.
- **Your browser** — `localStorage` preferences and cached API responses.

## 4. Legal basis (GDPR / UK GDPR)

We rely on the following legal bases, depending on jurisdiction:

- **Consent** — for precise GPS collection and for sharing location with the AI
  advisor (browser permission prompts + explicit disclosure).
- **Legitimate interest / vital interests** — processing location to provide
  life-safety and emergency routing during a disaster.
- **Contract** — where processing is needed to provide the requested service.

## 5. Data retention & deletion

- Alert/emergency records: 90 days.
- Family locations: retained until a family member is removed or you delete the
  profile. You can delete data via the Profile screen or by emailing
  ryanthuta77@gmail.com.
- `localStorage` data: clearing your browser data removes it.

## 6. Your rights

Where applicable law grants them, you may access, correct, export, or delete
your personal data, withdraw consent, and object to or restrict processing.
Submit requests to ryanthuta77@gmail.com.

## 7. Children

The service is not directed at children under 16. We do not knowingly
collect their data.

## 8. Security

- API keys live in server-side environment variables only (`SETUP.md`,
  `.env.local` is gitignored and not committed).
- Transmission to Supabase/Resend is TLS-encrypted.
- Note: `accounts.txt` (gitignored demo credentials) is for local testing only
  and must be removed/rotated before production.

## 9. International transfers

Groq, Supabase, and Resend may process data outside the EU/UK. We rely on
appropriate safeguards (Standard Contractual Clauses) where required. Confirm
the applicable regions with each provider before launch.

## 10. Changes

We will post material changes to this policy here and update the effective date.

## 11. Contact

Questions: ryanthuta77@gmail.com · Data Protection contact: ryanthuta77@gmail.com.

---

### Required implementation steps before launch

- [ ] Publish this policy at a public, linked URL and link it from the app (e.g., in the footer/Profile).
- [ ] Add an explicit consent toggle for the **AI advisor** before any coordinates/context are sent to Groq.
- [ ] Add a "Delete my data" flow.
- [ ] Sign data-processing agreements (DPA) with **Supabase**, **Resend**, and **Groq**.
- [ ] Remove `accounts.txt` demo credentials and rotate any real credentials.
- [ ] Complete a DPIA if family live-location sharing is offered in the EU/UK.
