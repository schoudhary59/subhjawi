# SafeStreet AI — v7 MasterPrompt
## Complete Rebuild Specification for AI Models

> Use this prompt to rebuild, extend, or fork SafeStreet AI using any AI coding assistant.

---

## PROJECT IDENTITY

**Product Name**: SafeStreet AI  
**Version**: v7 — Final Launch Release  
**Team**: DeepBuild Warriors  
**Event**: WWV Hackathon 2026  
**Stack**: Single-file React 18 (Babel CDN) + Leaflet 1.9.4  
**Deploy**: Single HTML file — Netlify / GitHub Pages / local  

---

## CORE MISSION

Build a premium AI-powered road safety intelligence platform as a single deployable HTML file.

**Design Philosophy**: Bloomberg Terminal intelligence × Tesla automotive interface × Apple Maps clarity

The app must feel like a professional product used by safety agencies, not a hackathon demo.

---

## TECH STACK (FIXED — DO NOT CHANGE)

```html
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://unpkg.com/leaflet.heat/dist/leaflet-heat.js"></script>
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
```

**Fonts** (Google Fonts):
- `Barlow Condensed` — headings, labels, nav
- `DM Sans` — body text
- `Fira Code` — data, numbers, metrics

**Real APIs used**:
- Nominatim: `https://nominatim.openstreetmap.org/search`
- Nominatim reverse: `https://nominatim.openstreetmap.org/reverse`
- OSRM: `https://router.project-osrm.org/route/v1/driving/`
- Overpass: `https://overpass-api.de/api/interpreter`
- Claude AI: `https://api.anthropic.com/v1/messages` (model: `claude-sonnet-4-20250514`)
- Map tiles: CartoDB Dark `https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png`

---

## COLOR SYSTEM

```css
:root {
  /* Obsidian backgrounds */
  --b0:#040408; --b1:#07080f; --b2:#0c0d18; --b3:#11121f; --b4:#161728; --b5:#1d1f34;

  /* Text scale */
  --t0:#f4f5f7; --t1:#a8adc4; --t2:#5c6080; --t3:#363a56;

  /* Safety Orange (primary) */
  --or:#f97316; --or2:#fb923c; --or3:#fed7aa; --orD:rgba(249,115,22,.14);

  /* Data Cyan (secondary) */
  --cy:#06b6d4; --cy2:#22d3ee; --cyD:rgba(6,182,212,.12);

  /* Status colors */
  --gn:#22c55e; --gn2:#4ade80; --gnD:rgba(34,197,94,.12);
  --am:#eab308; --am2:#facc15; --amD:rgba(234,179,8,.12);
  --rd:#ef4444; --rd2:#f87171; --rdD:rgba(239,68,68,.14);

  /* Fonts */
  --fh:'Barlow Condensed',sans-serif;
  --fb:'DM Sans',sans-serif;
  --fm:'Fira Code',monospace;
}
```

---

## LAYOUT ARCHITECTURE

**Critical — fixes map overlap:**

```
.app { display:flex; flex-direction:column; height:100dvh; overflow:hidden; }
.map-page { flex:1; position:relative; overflow:hidden; display:flex; flex-direction:column; }
.map-container { flex:1; position:relative; overflow:hidden; min-height:0; }
#map-el { width:100%; height:100%; }
.nav { flex-shrink:0; height:62px; } /* never overlapped */
```

The ticker and header always sit above the map container. The map fills its flex container only.

---

## APP SCREENS (12 total)

### 1. Splash Animation
- Dark obsidian background with grid overlay
- 3 animated ripple rings (CSS `@keyframes ripple`)
- App icon (88×88px rounded square, border glow)
- App name + tagline
- Wordmark/logo below name
- Progress bar (0→100%) with 4 API status dots (OSM, OSRM, OVERPASS, AI)
- Auto-advances to Onboarding when progress = 100%
- Team logo in footer (opacity 0.45)

### 2. Onboarding (4 slides)
Slide 1: Road Safety Intelligence · icon 🛡️ · color var(--or)
Slide 2: 3 Cities. Millions Protected. · icon 🌍 · color var(--cy)
Slide 3: Drive Safe. Earn Rewards. · icon 🏆 · color var(--gn)
Slide 4: Emergency Ready · icon ❤️‍🔥 · color var(--rd)

Each slide has: large icon orb, title, body text, 2 stat cards, animated progress dots
Actions: Next button (btn-or) + Skip, or final "Start Driving →"
Store completion: `localStorage.setItem('ssf_ob','1')`

### 3. Map Screen
Layout: flex column inside .map-page
- Leaflet dark map (CartoDB Dark tiles)
- Crash heatmap layer (leaflet.heat)
- Traffic zone labels (Leaflet divIcon)
- AI Risk Zone polygons (dashed borders)
- Hospital markers (🏥) from Overpass API
- Police markers (👮) from Overpass API
- Community hazard markers (emoji icons)
- Dual route overlay: orange (current) + green (AI safer)

Floating UI (position:absolute over map):
- Top-left: App logo pill + CityPill dropdown
- Top-right: SOSBtn (fixed position)
- Top-left below logo: API status badges (OSM ✓ / OSRM ✓)
- Below API status: Alert cards (dismissible, 2 max)
- Heavy traffic banner → tap to go to Traffic screen
- Right side: Map control buttons (GPS, Panel, Route, Nav, Center)
- Layer panel (toggles)
- Bottom-left: Report Hazard button / hazard type selector
- Bottom-left (above report): CO2Widget (floating, accumulating)
- Bottom-right: Risk density legend

### 4. Traffic / Route AI Screen
**4 tabs**: Live Traffic | AI Route | Risk Windows | CO₂

**Live Traffic tab**:
- 3-cell summary grid: Heavy/Moderate/Clear counts
- Per-route congestion bars with percentage (color-coded)
- AI suggestion card when heavy traffic: alternate route + CO₂ savings
- Weather card with 4-hour forecast strip

**AI Route tab**:
- Vehicle type selector (6 types with g/mi labels)
- GPS button to auto-fill start address
- From/To text inputs
- Analyze Route + CO₂ button (calls Nominatim + OSRM + Claude AI)
- Results: RiskDial + risk level + confidence + distance/duration
- AI recommendation card (green, with alternate route + delay/CO₂ savings)
- Identified risks list
- CO₂ trip card (your vehicle vs EV vs alternate)
- Turn-by-turn steps (from OSRM)
- Start Navigation button

**Risk Windows tab**:
- 4 time periods: Morning Rush / Midday / Evening Peak / Late Night
- Per-corridor risk bars with peak hours and trend

**CO₂ tab**:
- Live totals (today's g, total miles, CO₂ kg)
- Vehicle comparison bar chart (all 7 types)
- 4 awareness tips
- Yearly projection card

### 5. Analytics Screen (4 tabs)
City | AI | Global | Fleet

City: crash count/alerts/responders grid, risk corridors list, city stats
AI: Claude model performance metrics
Global: platform-wide metrics, 3-city comparison cards
Fleet: active/alert/total grid, per-vehicle cards with ScoreRing

### 6. SOS Screen
- Auto-GPS on mount (api.gps() → reverseGeocode)
- Manual "Update My Location" GPS button
- Large 🚨 emoji with pulse + glow animation
- 6-step emergency dispatch animation:
  1. GPS Location (shows address)
  2. 911 Connected
  3. Contacts Alerted
  4. Responders Dispatched
  5. Hospital Located (nearest from city data)
  6. Police En Route
- Trauma center card (appears at step 5+)
- Cancel Emergency button

### 7. Community Screen (3 tabs)
Feed | Report | Stats

Feed: Hazard cards with upvote buttons, confirmed badges, time ago
Report: Guide with hazard types grid, instructions to use map
Stats: Hazard type breakdown with mini bar chart

### 8. Driver Profile (4 tabs)
Profile | Weekly Summary | Global Leaderboard | Achievements

Profile: Share card hero, 4-stat grid (pts/streak/miles/impact), 🔥 Streak card, Daily Score bar chart, Community Impact Score
Weekly: 7-day bar chart, highlights list
Leaderboard: 5-person ranking with badges and streak
Achievements: 3×2 grid with earned/unearned badges

### 9. Health Monitor
BPM counter (large Fira Code), SpO₂/HRV/stress grid, ECG trace bar chart
Demo sequence: Normal → Elevated → Cardiac Alert → Auto Emergency
Cardiac alert screen with auto-911 flow

### 10. More / Settings
Demo Mode toggle, Voice Alerts toggle, Language selector (5 languages), Feature buttons list, Team logo footer

### 11. Post-Accident Hub
8-step checklist with progress bar, tap to check/uncheck each item

### 12. Nearby Services
Hospitals + Police from city data, with distances and Google Maps navigation links

---

## MULTI-LANGUAGE SYSTEM

```javascript
const TR = {
  en: { map:'Map', route:'Route AI', ... },
  es: { map:'Mapa', route:'Ruta IA', ... },
  fr: { map:'Carte', route:'Route IA', ... },
  ko: { map:'지도', route:'AI 경로', ... },
  ar: { map:'الخريطة', route:'مسار ذكاء اصطناعي', ... },
};

const LANG_META = {
  en: { label:'English', flag:'🇺🇸', dir:'ltr' },
  es: { label:'Español', flag:'🇪🇸', dir:'ltr' },
  fr: { label:'Français', flag:'🇫🇷', dir:'ltr' },
  ko: { label:'한국어', flag:'🇰🇷', dir:'ltr' },
  ar: { label:'العربية', flag:'🇸🇦', dir:'rtl' },
};

let _lang = localStorage.getItem('ssf_lang') || 'en';
const t = key => TR[_lang]?.[key] || TR.en[key] || key;

// Apply RTL on language change:
document.documentElement.setAttribute('dir', LANG_META[lang].dir);
```

**Keys to translate** (minimum required):
`map, route, analytics, sos, more, routeAI, liveTraffic, community, profile, fleet, health, accident, nearby, responder, features, demoMode, voiceAlerts, language, from, to, analyzeRoute, analyzing, useMyLocation, locating, reportHazard, selectHazardType, cancel, safeRoute, heavyTraffic, aiRerouting, co2, onboard1Title, onboard2Title, onboard3Title, onboard4Title, next, skip, startDriving, streak, startMonitor, cancelEmergency`

---

## GPS SYSTEM

```javascript
const api = {
  gps: () => new Promise((res, rej) =>
    navigator.geolocation
      ? navigator.geolocation.getCurrentPosition(
          p => res({ lat: p.coords.latitude, lng: p.coords.longitude }),
          rej,
          { enableHighAccuracy: true, timeout: 10000 }
        )
      : rej(new Error('No geolocation'))
  ),
  reverseGeocode: async (lat, lng) => {
    const r = await fetch(`https://nominatim.openstreetmap.org/reverse?lat=${lat}&lon=${lng}&format=json`);
    const d = await r.json();
    return d.display_name || null;
  }
};
```

**GPSButton component** — reusable button with 3 states: idle | loading | done | error

Used in:
1. Map right-side controls → center map + add user marker
2. Route AI "From" input → auto-fill address  
3. SOS screen → auto-populate location
4. Navigation mode → GPS active indicator

---

## CO₂ TRACKING SYSTEM

```javascript
const CO2_FACTORS = {
  sedan:251, suv:354, truck:414, hybrid:133, electric:0, moto:107, bus:89
};

// Per-vehicle awareness messages
const CO2_MSGS = {
  sedan: (g, mi) => `${g}g CO₂ for ${mi} miles. Switching to hybrid saves 47%.`,
  electric: (_, mi) => `Zero emissions for ${mi} miles! Saving ~${mi*251}g vs sedan.`,
  // ... etc
};

const calcCO2 = (mi, type='sedan') => {
  const g = mi * (CO2_FACTORS[type] || 251);
  return { g: Math.round(g), kg: (g/1000).toFixed(2), msg: CO2_MSGS[type]?.(Math.round(g), mi) };
};

// Persistence
ls.addCO2 = (g) => {
  const total = parseFloat(localStorage.getItem('ssf_co2') || '0') + g;
  localStorage.setItem('ssf_co2', total.toFixed(0));
  return total;
};
```

**CO2Widget** — floating div over map, shows accumulating grams, rising particle animation
**CO2Banner** — full-width panel shown after route analysis with awareness message
**CO2 Tab** — full analytics in Traffic screen

---

## TRAFFIC CONGESTION SYSTEM

```javascript
// City traffic data structure (add congestion % field)
traffic: [
  { id:'t1', name:'...', short:'...', level:'heavy', delay:18, congestion:87, incidents:2 },
  // ...
]

// Congestion color helper
const congColor = c => c>=80 ? 'var(--rd)' : c>=55 ? 'var(--am)' : 'var(--gn)';

// AI suggestion when heavy
if (tz.level === 'heavy') {
  // Show: "AI SUGGESTION: Use [alternate] — saves ~Xmin + Yg CO₂"
  const altRoute = c.traffic.find(z => z.level !== 'heavy');
  const savedCO2 = Math.round(tz.delay / 60 * CO2_FACTORS[vType]);
}
```

---

## LOCAL STORAGE SCHEMA

```javascript
const ls = {
  'ssf_ob':   '1',           // onboarding complete
  'ssf_lang': 'en',          // selected language
  'ssf_pts':  '342',         // total points (int)
  'ssf_sc':   '82',          // driver safety score (int)
  'ssf_str':  '14',          // day streak (int)
  'ssf_co2':  '1240',        // total CO₂ emitted (grams float)
  'ssf_miles':'47.2',        // total miles driven (float)
  'ssf_vt':   'sedan',       // selected vehicle type
  'ssf_hz':   '[{...}]',     // JSON array of community hazards
};
```

---

## AI ROUTE ANALYSIS PROMPT

```javascript
const prompt = `Route: "${from}" → "${to}", ${city} ${state}. 
Distance: ${dist} mi. Duration: ~${durMin}min.
Heavy congestion routes: ${heavyRoutes}.
Hotspot corridors: ${corridors}.
Vehicle: ${vType} (${g}g/mi CO₂). This trip: ${co2.g}g CO₂.
Weather: ${cond}, visibility ${vis}, impact: ${impact}.
Delay estimate: +${delay}min current. Alternative: +${altDelay}min.

Respond ONLY with valid compact JSON (no markdown fences):
{
  "score": integer(0-100),
  "level": "LOW|MODERATE|HIGH|CRITICAL",
  "confidence": integer(70-98),
  "exp": "1 sentence navigation-style summary",
  "risks": ["r1", "r2", "r3"],
  "rec": "clear avoidance suggestion",
  "alt": "alternate route name",
  "altDesc": "why it's better",
  "timeWindow": "peak risk time today",
  "delay": ${delay},
  "altDelay": ${altDelay},
  "co2tip": "CO2 awareness message",
  "savedCO2": "CO2 saved by alt route in grams",
  "voice": "short voice alert if score>=50 else null"
}`;

const systemPrompt = 'You are SafeStreet AI navigation assistant. Reply ONLY valid compact JSON. Be direct, navigation-style.';
```

---

## CITY DATABASE STRUCTURE

```javascript
const CITIES = {
  montgomery: {
    id: 'montgomery', name: 'Montgomery', state: 'AL', flag: '🏙️', pop: '200K',
    center: [32.3792, -86.3077], zoom: 12,
    stats: { crashes:261, response:4.2, alerts:4, responders:3, risk:68, trend:'+4%', protected:4847 },
    corridors: [
      { name:'...', crashes:47, risk:88, lat:32.375, lng:-86.295, trend:'+12%', peakHr:'5–7pm' },
      // 6 total
    ],
    traffic: [
      { id:'t1', name:'Atlanta Hwy (I-85 N)', short:'Atlanta Hwy', level:'heavy', delay:18, color:'#ef4444', incidents:2, congestion:87 },
      // 5 total
    ],
    weather: { temp:74, cond:'Partly Cloudy', vis:'8 mi', wind:'9 mph SW', rain:false, icon:'⛅', impact:'Low',
      forecast: [{ t:'Now', ic:'⛅', h:74 }, ...] },
    hosp: [{ name:'...', addr:'...', phone:'...', lat:..., lng:..., dist:'1.4 mi', eta:'5 min', trauma:true }],
    police: [{ name:'...', addr:'...', phone:'...', lat:..., lng:..., dist:'0.9 mi', eta:'4 min' }],
  },
  atlanta: { /* same structure */ },
  chicago: { /* same structure */ },
};
```

---

## VIRAL DRIVER FEATURES

```javascript
// Weekly safety summary
const WEEKLY_DATA = [72,68,75,81,65,78,todayScore]; // last 7 days
const weekAvg = Math.round(WEEKLY_DATA.reduce((s,v)=>s+v,0)/WEEKLY_DATA.length);
const weekTrend = todayScore >= weekAvg ? '+'+Math.abs(todayScore-weekAvg) : '-'+Math.abs(todayScore-weekAvg);

// Community impact score (composite)
const communityImpact = Math.min(100, Math.round(points/12 + hazardReports*8));

// Day streak (increments daily, resets if gap)
// Stored in localStorage as 'ssf_str'

// Daily score update
// Increases by +4 if route score < 50 (safe choice)
// Decreases by -2 if route score >= 50 (risky choice)
```

---

## COMPONENT STRUCTURE

```
App
├── Onboarding (phase: splash | slides)
├── VoiceAlert (fixed overlay)
├── CO2Banner (fixed bottom overlay)
├── IncidentTicker (top bar on map/analytics)
├── MapScreen
│   ├── Leaflet Map
│   ├── CityPill
│   ├── SOSBtn
│   ├── GPSButton
│   ├── CO2Widget
│   └── NavigationMode (overlay)
├── TrafficScreen
│   ├── Live Traffic tab
│   ├── AI Route tab (GPSButton)
│   ├── Risk Windows tab
│   └── CO₂ tab
├── Analytics
├── SOSScreen (GPSButton)
├── MoreScreen
│   └── Language Selector
├── CommunityScreen
├── DriverProfile
│   ├── Profile tab (streak, weekly chart, impact)
│   ├── Weekly Summary tab
│   ├── Leaderboard tab
│   └── Achievements tab
├── HealthMonitor
├── ResponderScreen
├── PostAccident
└── NearbyScreen
```

---

## SHARED COMPONENTS

**RiskDial** — SVG circular progress, 4-segment track, animated fill, glowing color
**ScoreRing** — SVG ring for driver score (compact version)
**SOSBtn** — Hold-to-activate with countdown (3s)
**VoiceAlert** — Top banner, auto-speaks text, auto-dismiss 7s
**CO2Widget** — Floating mini widget with rising CO₂ particles
**CO2Banner** — Full-width awareness panel with vehicle-specific message
**GPSButton** — Reusable with 4 states (idle/loading/done/error)
**IncidentTicker** — Scrolling news ticker with colored severity
**CityPill** — City selector dropdown
**DriverProfile/ScoreRing** — Animated SVG ring for safety score

---

## ANIMATIONS

```css
@keyframes ripple { 0%{transform:scale(1);opacity:.8;} 100%{transform:scale(3.5);opacity:0;} }
@keyframes float { 0%,100%{transform:translateY(0);} 50%{transform:translateY(-8px);} }
@keyframes glowOr { 0%,100%{filter:drop-shadow(0 0 4px var(--or));} 50%{filter:drop-shadow(0 0 16px var(--or));} }
@keyframes co2Rise { 0%{opacity:.7;transform:translateY(0);} 100%{opacity:0;transform:translateY(-28px);} }
@keyframes tickScroll { 0%{transform:translateX(0);} 100%{transform:translateX(-50%);} }
@keyframes slideUpFade { from{opacity:0;transform:translateY(20px);} to{opacity:1;transform:translateY(0);} }
@keyframes borderGlow { 0%,100%{box-shadow:0 0 0 0 rgba(6,182,212,.3);} 50%{box-shadow:0 0 0 4px rgba(6,182,212,.1);} }
```

---

## WHAT TO ADD NEXT (v8 Ideas)

1. **Real-time traffic API** (Google Maps or HERE Traffic)
2. **Push notifications** (PWA service worker)
3. **Offline mode** (cache API data)
4. **User accounts** (Supabase auth)
5. **More cities** (add Houston, LA, NYC)
6. **Photo hazard reports** (camera API)
7. **Insurance integration** (telematics data)
8. **Fleet admin dashboard** (separate page)
9. **OBD-II car data** (real CO₂ from vehicle sensors)
10. **AI chatbot** (Claude conversational assistant in-app)

---

## DEPLOYMENT REQUIREMENTS

- Single `.html` file (all assets embedded as base64)
- No backend required
- No build step
- CORS-compatible with all listed APIs
- Works on all modern browsers + mobile Safari
- PWA-ready (add manifest.json for full PWA)
- `netlify.toml` included for header/CSP config
- `_redirects` for SPA routing

---

*SafeStreet AI v7 MasterPrompt · DeepBuild Warriors · WWV Hackathon 2026*
*This prompt is sufficient to rebuild the entire system from scratch.*
