# JOCO Shift — Courier Shift Companion
### A Product Spec for an AI Agent to Build

> **Tagline:** Every minute on a bike counts. JOCO Shift cuts the mental overhead so couriers ride smarter, not harder.

---

## The Problem

A JOCO delivery courier juggles a dozen invisible tasks every shift:
- Where can I stop to use the bathroom without losing my rating?
- Am I in a good earning zone right now, or should I reposition?
- Is the weather about to turn? Should I grab a poncho at the next hub?
- I've been riding 5 hours — am I even making good money, or just exhausted?

No single tool answers all of this. Couriers cobble together Google Maps, weather apps, the JOCO app, a mental earnings spreadsheet, and vibes. **JOCO Shift replaces that stack with one focused screen.**

---

## Who This Is For

**Primary user:** Full-time JOCO delivery courier in a dense urban environment (NYC, Chicago, SF, LA). Works 6–10 hour shifts, relies on this income, values speed and reliability over features. Likely accessing on a phone mounted on handlebars.

**Secondary user:** Part-time / gig worker doing 3–4 hour blocks, needs quick orientation to the best earning zones before starting.

---

## Product Overview

JOCO Shift is a **mobile-first web app** (PWA) with three tightly integrated panels:

1. **The Map** — Live map showing pit stops (restrooms, JOCO hubs, fuel spots) layered over a courier-optimized dark basemap. One-tap routing to the nearest stop.

2. **The Dashboard** — Live shift stats: active time, estimated hourly rate, zone demand heat, fatigue nudge, and one-line AI insight.

3. **The Quick Log** — Three-tap interactions: report a hazard, rate a restroom, flag a road condition. Feeds the crowdsourced reliability layer.

---

## Core Features (MVP)

### 1. Smart Pit Stop Map
- Dark-mode map (Mapbox) with custom courier layer
- Three stop types shown as distinct icons:
  - **Restroom** (sourced from Overpass API + crowdsourced reliability score)
  - **JOCO Hub** (mock/static data; swap-ready hubs with bike availability)
  - **Fuel Stop** (cafes/pharmacies with courier-confirmed access, sourced from Google Places API)
- Filter toggle: show all / restrooms only / hubs only
- One-tap: "Route me to the nearest stop" using Mapbox Directions API
- Each stop card shows: distance, ETA, reliability score (emoji + number), "Access confirmed" badge for partner locations

### 2. Shift Intelligence Strip
A persistent bottom strip (not a drawer — always visible) showing:
- **Shift timer:** HH:MM active ride time
- **Est. $/hr:** Manual delivery count input × avg fare ÷ shift time
- **Zone demand:** Color ring (green / yellow / red) based on OpenWeatherMap + time-of-day heuristics
- **Fatigue nudge:** After 3h continuous, surface "You've been riding 3h — nearest hub is 4 min away"
- **AI Insight line:** One sentence from Claude API, refreshed every 20 min, e.g., "Lunch surge ending in ~15 min — consider moving toward the Financial District"

### 3. Quick Log (Crowdsource Layer)
Three fast-input flows accessible from a floating action button:
- **Rate a restroom:** Emoji picker (clean / ok / avoid) + "access works" toggle + optional note. Submits to Supabase real-time table.
- **Flag a hazard:** Tap hazard type (pothole / construction / flooding / theft hotspot) → auto-pins to current GPS location.
- **Confirm hub status:** "Bikes available?" Y/N at current JOCO hub.

### 4. Weather Alert Banner
- Pulls from OpenWeatherMap Current + 1-hour forecast
- Shows persistent banner when: rain likely in < 30 min, wind > 20 mph, temp < 35°F or > 95°F
- One-tap: "Find nearest hub for gear" (routes to nearest hub with essentials)

---

## Design Direction for the Building Agent

**Aesthetic: Industrial Mission Control — Warm Dark**

Think less "consumer app" and more "dispatch dashboard meets analog instrument panel." This is a tool a courier trusts with their livelihood — it should feel authoritative, legible at a glance, and a little rugged.

### Color Palette
```css
--bg-base:       #0F0E0C;   /* near-black, warm undertone */
--bg-surface:    #1A1916;   /* card / panel background */
--bg-elevated:   #242220;   /* elevated elements */
--border:        #2E2C29;   /* subtle dividers */
--amber-primary: #F59E0B;   /* primary accent — courier visibility orange */
--amber-dim:     #92610A;   /* dimmed accent for secondary elements */
--green-go:      #22C55E;   /* good zone / open / confirmed */
--red-stop:      #EF4444;   /* hazard / avoid / alert */
--yellow-caution:#EAB308;   /* caution state */
--text-primary:  #F5F0E8;   /* warm off-white body text */
--text-secondary:#9B9488;   /* muted labels */
--text-dim:      #5C584F;   /* very muted / disabled */
```

### Typography
- **Display / Labels:** `IBM Plex Mono` — monospace for numbers, stats, distances. Feels like a dispatch terminal.
- **Body / UI text:** `DM Sans` — humanist sans, warm, readable at small sizes on a phone screen in sunlight.
- **Map callouts:** `IBM Plex Mono` 11px for stop labels.

### Layout Principles
- **Full-height map** as the base layer — the map IS the app, not a component inside it.
- **Bottom sheet** (non-modal, always partially visible) for Shift Intelligence Strip — 80px collapsed, 340px expanded.
- **Floating action cluster** bottom-right: Quick Log FAB + filter toggles.
- **Top status bar** slim (44px): shift timer + weather alert badge. No nav, no tabs.
- Map stops rendered as custom SVG markers with amber glow pulse on "best match" recommendation.

### Motion
- Stop recommendation: amber pulse ring animation (CSS keyframes) on the best nearby stop.
- Dashboard strip expansion: spring easing, 280ms.
- Quick Log submit: checkmark stamp animation — satisfying confirmation for a one-hand interaction.
- Weather banner: slides down from top with subtle shake on severe alert.
- AI insight line: fade-crossfade transition when text refreshes.

### Mobile-First Specifics
- Minimum tap target: 48×48px (handlebar-friendly with gloves)
- High-contrast text on map overlays (text-shadow black on amber)
- "Eyes-free" mode consideration: key stats in large type center-bottom strip
- Bottom sheet drag handle prominent — courier can expand with thumb without looking

---

## Tech Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | **Next.js 14** (App Router) | PWA support, API routes for key proxying, SSR for fast initial load |
| Language | **TypeScript** | Type safety for API responses, location data |
| Styling | **Tailwind CSS** + CSS variables | Utility classes + custom design tokens |
| Map | **Mapbox GL JS** + `react-map-gl` | Best custom dark basemap, Directions API, great mobile perf |
| Animation | **Framer Motion** | Spring physics for bottom sheet, marker animations |
| Real-time DB | **Supabase** | Crowdsource quick log submissions, real-time restroom scores |
| AI | **Claude API** (`claude-sonnet-4-6`) | Shift insight generation |
| PWA | `next-pwa` | Installable, offline map tile cache |
| Icons | `lucide-react` | Clean, consistent icon set |
| State | **Zustand** | Lightweight client state for shift timer, filters, bottom sheet state |

---

## API Integrations

### 1. Mapbox GL JS
- **Purpose:** Base map rendering, stop routing
- **Endpoints used:**
  - Map style: `mapbox://styles/mapbox/dark-v11` as starting point, customized
  - Directions: `GET https://api.mapbox.com/directions/v5/mapbox/cycling/{coords}`
    - Profile: `cycling` (not driving)
    - Params: `steps=true&geometries=geojson&overview=full`
  - Geocoding (reverse for current location label): `GET https://api.mapbox.com/geocoding/v5/mapbox.places/{lng},{lat}.json`
- **Auth:** `MAPBOX_PUBLIC_TOKEN` env var (client-safe)

### 2. Overpass API (OpenStreetMap) — Free, no key required
- **Purpose:** Find public restrooms near current location
- **Endpoint:** `POST https://overpass-api.de/api/interpreter`
- **Query template:**
  ```
  [out:json][timeout:10];
  (
    node["amenity"="toilets"](around:1000,{lat},{lng});
    node["toilets"="yes"](around:1000,{lat},{lng});
  );
  out body;
  ```
- **Returns:** lat/lng + tags (access, fee, opening_hours, wheelchair)
- **Enrich with:** Supabase crowdsource score JOIN on osm_id

### 3. Google Places API (Nearby Search)
- **Purpose:** Find cafes/pharmacies confirmed by couriers as access-friendly
- **Endpoint:** `GET https://maps.googleapis.com/maps/api/place/nearbysearch/json`
- **Params:** `location={lat},{lng}&radius=500&type=cafe|pharmacy&key={GOOGLE_PLACES_KEY}`
- **Filter:** Only show places with `opening_hours.open_now: true`
- **Auth:** `GOOGLE_PLACES_KEY` server-side only (Next.js API route proxy)

### 4. OpenWeatherMap API
- **Purpose:** Weather alert banner + zone demand signal
- **Endpoints:**
  - Current + 1h forecast: `GET https://api.openweathermap.org/data/3.0/onecall?lat={lat}&lon={lng}&exclude=minutely,daily&appid={OWM_KEY}`
  - Alert trigger conditions: `rain.1h > 0.5mm`, `wind_speed > 9 m/s`, `temp < 2°C or > 35°C`
- **Auth:** `OWM_API_KEY` server-side via Next.js API route

### 5. Claude API (`claude-sonnet-4-6`)
- **Purpose:** Generate the one-line AI shift insight
- **Endpoint:** `POST https://api.anthropic.com/v1/messages`
- **System prompt:**
  ```
  You are a concise, practical delivery courier shift advisor.
  Given shift data, output exactly ONE sentence (max 20 words) of actionable advice.
  Never use filler phrases. Be specific and direct.
  ```
- **User message payload:**
  ```json
  {
    "shift_minutes": 180,
    "deliveries": 8,
    "current_zone": "Midtown",
    "weather": "cloudy, 12°C, no rain",
    "time_of_day": "13:45",
    "day_of_week": "Thursday"
  }
  ```
- **Auth:** `ANTHROPIC_API_KEY` server-side only (API route)
- **Rate limit:** Call max once per 20 minutes per user; cache response in Zustand

### 6. Supabase
- **Purpose:** Crowdsourced stop reliability + hazard reports
- **Tables:**

  ```sql
  -- restroom_ratings
  id uuid primary key default gen_random_uuid(),
  osm_id text,                    -- links to Overpass OSM node
  place_lat float8,
  place_lng float8,
  rating int check (rating in (1,2,3)),  -- 1=avoid, 2=ok, 3=clean
  access_works boolean,
  submitted_at timestamptz default now(),
  session_id text                 -- anonymous session, no auth required

  -- hazard_reports
  id uuid primary key default gen_random_uuid(),
  hazard_type text,               -- pothole|construction|flooding|theft
  lat float8,
  lng float8,
  submitted_at timestamptz default now(),
  expires_at timestamptz          -- auto-expire after 4h

  -- hub_status
  id uuid primary key default gen_random_uuid(),
  hub_id text,
  bikes_available boolean,
  reported_at timestamptz default now()
  ```

- **Real-time subscription:** `restroom_ratings` table — live score updates on map

### 7. Browser Geolocation API (Native)
- **Purpose:** Current courier position
- **Usage:** `navigator.geolocation.watchPosition()` with 5s interval
- **Fallback:** Manual location search input if permission denied

---

## File & Component Structure

```
joco-shift/
├── app/
│   ├── layout.tsx              # Root layout, PWA meta, font loading
│   ├── page.tsx                # Main app shell — full-height map + overlays
│   ├── api/
│   │   ├── weather/route.ts    # Proxy: OpenWeatherMap
│   │   ├── places/route.ts     # Proxy: Google Places
│   │   ├── insight/route.ts    # Proxy: Claude API
│   │   └── directions/route.ts # Proxy: Mapbox Directions (hide token)
│   └── globals.css             # CSS variables, font imports, base resets
│
├── components/
│   ├── map/
│   │   ├── ShiftMap.tsx        # react-map-gl wrapper, custom style, markers
│   │   ├── StopMarker.tsx      # SVG marker + pulse animation for each stop type
│   │   └── HazardMarker.tsx    # Hazard pin with type icon
│   │
│   ├── dashboard/
│   │   ├── ShiftStrip.tsx      # Bottom sheet container (collapsed/expanded)
│   │   ├── ShiftStats.tsx      # Timer, $/hr, delivery count
│   │   ├── ZoneDemand.tsx      # Color ring + zone label
│   │   ├── FatigueNudge.tsx    # Appears at 3h / 5h / 7h thresholds
│   │   └── AIInsight.tsx       # One-line Claude insight with refresh
│   │
│   ├── stops/
│   │   ├── StopCard.tsx        # Popup/sheet card for a selected stop
│   │   ├── StopList.tsx        # Scrollable list of nearby stops (expanded state)
│   │   └── RouteButton.tsx     # "Take me here" CTA
│   │
│   ├── quicklog/
│   │   ├── QuickLogFAB.tsx     # Floating action button cluster
│   │   ├── RateRestroom.tsx    # Emoji rating flow
│   │   ├── FlagHazard.tsx      # Hazard type selector
│   │   └── ConfirmHub.tsx      # Hub Y/N confirmation
│   │
│   └── alerts/
│       └── WeatherBanner.tsx   # Top slide-down banner
│
├── hooks/
│   ├── useGeolocation.ts       # watchPosition with permission handling
│   ├── useNearbyStops.ts       # Fetches + merges Overpass + Places + Supabase scores
│   ├── useWeatherAlert.ts      # Polls OWM every 10 min
│   ├── useShiftTimer.ts        # Elapsed time, deliveries count, $/hr calc
│   └── useAIInsight.ts         # 20-min interval Claude fetch with cache
│
├── lib/
│   ├── overpass.ts             # Overpass query builder + response parser
│   ├── supabase.ts             # Supabase client init
│   ├── mapbox.ts               # Mapbox config, custom layer styles
│   └── types.ts                # Shared TypeScript interfaces
│
├── store/
│   └── shiftStore.ts           # Zustand: location, stops, sheet state, filters
│
└── public/
    ├── manifest.json           # PWA manifest
    └── icons/                  # App icons for install prompt
```

---

## Data Models (TypeScript)

```typescript
// lib/types.ts

export type StopType = 'restroom' | 'hub' | 'fuel';

export interface Stop {
  id: string;
  type: StopType;
  lat: number;
  lng: number;
  name: string;
  distance_m: number;       // calculated from current position
  eta_min: number;          // from Mapbox Directions
  reliability_score: number; // 0–100, derived from Supabase ratings
  access_confirmed: boolean;  // partner location or community-confirmed
  open_now: boolean;
  tags?: Record<string, string>; // OSM tags or Places details
}

export interface HazardReport {
  id: string;
  type: 'pothole' | 'construction' | 'flooding' | 'theft';
  lat: number;
  lng: number;
  submitted_at: string;
  expires_at: string;
}

export interface ShiftState {
  start_time: number;       // Date.now() when shift started
  deliveries: number;
  avg_fare: number;         // user-set, default $6.50
  current_zone: string;     // reverse geocoded neighborhood
  is_active: boolean;
}

export interface WeatherAlert {
  type: 'rain' | 'wind' | 'heat' | 'cold';
  message: string;
  severity: 'warning' | 'danger';
  forecast_minutes: number; // "in X minutes"
}

export interface RestroomRating {
  osm_id: string;
  rating: 1 | 2 | 3;
  access_works: boolean;
  session_id: string;
}
```

---

## Screen-by-Screen UI Spec

### Main Screen (Map View — Collapsed Strip)
```
┌─────────────────────────────────────┐
│ [⚡ 2:34:00]        [🌧 Rain in 12m] │  ← 44px top bar, amber timer, weather badge
├─────────────────────────────────────┤
│                                     │
│         MAPBOX DARK MAP             │  ← Full height, custom amber/dark style
│   [🚽]  [🏠]                        │  ← Stop markers, amber pulse on nearest
│              [📍 YOU]               │
│                      [⚠️]           │  ← Hazard pin
│                                     │
│                         [+] ← FAB  │  ← Quick Log FAB cluster, bottom right
├─────────────────────────────────────┤
│ ▬▬▬   [DRAG HANDLE]   ▬▬▬▬▬       │
│ 🟢 MIDTOWN  $18.40/hr  8 drops      │  ← Collapsed strip — 80px
└─────────────────────────────────────┘
```

### Main Screen (Strip Expanded)
```
┌─────────────────────────────────────┐
│ [⚡ 2:34:00]        [🌧 Rain in 12m] │
├─────────────────────────────────────┤
│         MAP (50% height)            │
├─────────────────────────────────────┤
│ ▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬       │
│                                     │
│  SHIFT INTELLIGENCE                 │
│  ┌──────────┐  ┌──────────────┐    │
│  │ $18.40   │  │  🟢 MIDTOWN  │    │
│  │ per hour │  │  High demand │    │
│  └──────────┘  └──────────────┘    │
│  ┌──────────────────────────────┐  │
│  │ 💡 Lunch rush peaks in 8 min │  │
│  │    — stay in FiDi for now    │  │ ← Claude AI insight
│  └──────────────────────────────┘  │
│                                     │
│  NEARBY STOPS                       │
│  ┌────────────────────────────────┐ │
│  │ 🚽 Starbucks – 3rd & Market   │ │
│  │    2 min  ●●●○○  Access ✓     │ │
│  │                  [ROUTE ME →] │ │
│  └────────────────────────────────┘ │
│  ┌────────────────────────────────┐ │
│  │ 🏠 JOCO Hub – Embarcadero      │ │
│  │    5 min  Bikes: 4 avail       │ │
│  │                  [ROUTE ME →] │ │
│  └────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Quick Log Flow (FAB expanded)
```
                    [🚽 Rate Stop]
                    [⚠️ Flag Hazard]
          [+] →    [✅ Hub Status]
```
Each taps open a half-sheet with 3-tap maximum interactions. Auto-dismiss after submit with stamp animation.

---

## Build Order for the Agent

Follow this sequence to ship a working MVP:

**Phase 1 — Foundation (get map + location working)**
1. Init Next.js 14 project with TypeScript + Tailwind
2. Install dependencies: `react-map-gl`, `framer-motion`, `zustand`, `lucide-react`, `@supabase/supabase-js`
3. Set up `globals.css` with full design token system (CSS variables from palette above)
4. Add font imports: IBM Plex Mono + DM Sans from Google Fonts
5. Build `useGeolocation` hook — watch position, handle permissions gracefully
6. Render Mapbox dark map centered on user location (`ShiftMap.tsx`)
7. Add user location dot marker (custom SVG, amber pulse)

**Phase 2 — Pit Stop Data**
8. Build `lib/overpass.ts` — query + parse nearby restrooms
9. Create `/api/places/route.ts` — proxy Google Places for cafes/pharmacies
10. Set up Supabase tables (`restroom_ratings`, `hazard_reports`, `hub_status`)
11. Build `useNearbyStops` hook — fetch + merge + score stops
12. Build `StopMarker.tsx` — 3 distinct SVG icons, amber pulse on nearest
13. Wire stops to map as interactive markers

**Phase 3 — Shift Intelligence Strip**
14. Build `useShiftTimer` — elapsed time, delivery counter, $/hr calc
15. Build `ShiftStrip.tsx` with Framer Motion spring drag
16. Build `ShiftStats.tsx`, `ZoneDemand.tsx`
17. Create `/api/weather/route.ts` — proxy OpenWeatherMap
18. Build `useWeatherAlert` + `WeatherBanner.tsx`
19. Create `/api/insight/route.ts` — proxy Claude API with system prompt
20. Build `useAIInsight` + `AIInsight.tsx` with fade crossfade

**Phase 4 — Quick Log**
21. Build `QuickLogFAB.tsx` — spring-animated expansion
22. Build three quick log flows with stamp-animation confirms
23. Wire Supabase mutations for each log type
24. Subscribe to real-time restroom rating updates → re-score markers

**Phase 5 — Polish + PWA**
25. Add top status bar with shift timer + weather badge
26. `WeatherBanner` slide-in on alert triggers
27. `FatigueNudge` component at 3h/5h/7h thresholds
28. Stop routing — integrate Mapbox Directions, draw route polyline in amber
29. PWA: `manifest.json`, service worker via `next-pwa`, offline tile cache
30. Final pass: tap targets, contrast ratios, font sizes for daylight readability

---

## Environment Variables Required

```env
MAPBOX_PUBLIC_TOKEN=        # Public — used client-side
GOOGLE_PLACES_KEY=          # Private — server-side API routes only
OWM_API_KEY=                # Private — server-side
ANTHROPIC_API_KEY=          # Private — server-side
NEXT_PUBLIC_SUPABASE_URL=   # Public
NEXT_PUBLIC_SUPABASE_ANON_KEY= # Public (row-level security enabled)
```

---

## Static Hub Data (Seed — JOCO Stations)

Until a live JOCO API is available, seed with mock hub data:

```typescript
// lib/joco-hubs.ts
export const JOCO_HUBS = [
  { id: 'hub_001', name: 'JOCO Hub – FiDi', lat: 37.7943, lng: -122.3989, bikes_available: 6 },
  { id: 'hub_002', name: 'JOCO Hub – SoMa', lat: 37.7785, lng: -122.4056, bikes_available: 3 },
  { id: 'hub_003', name: 'JOCO Hub – Mission', lat: 37.7601, lng: -122.4204, bikes_available: 8 },
  // Add city-appropriate hubs for target city
];
```

---

## Success Metrics (How to know it's working)

- [ ] Map renders with user location dot within 2 seconds of page load
- [ ] At least 5 restrooms visible within 1km of any urban location
- [ ] Strip expands/collapses smoothly, no layout shift
- [ ] Weather banner appears when mocking rain condition in OWM response
- [ ] Claude insight renders within 3 seconds, gracefully falls back if API unavailable
- [ ] Quick log submit shows stamp animation and updates marker score in < 1 second (Supabase real-time)
- [ ] "Route me" draws an amber cycling route polyline on map
- [ ] App installs as PWA on mobile Chrome/Safari

---

## What Makes This Unforgettable

The **amber-on-near-black industrial dashboard aesthetic** feels nothing like a consumer app. A courier using this mid-shift feels like they're looking at a **dispatch terminal built for them** — not a consumer tool retrofitted for their job. The one-line AI insight makes them feel like they have a smart dispatcher in their pocket. The crowdsourced reliability scores make every stop feel trustworthy rather than a gamble. That combination — authority + trust + speed — is the product.

---

*Built for the JOCO Vibe Olympics Challenge — February 2026*
