# Frontend Development Specification
## AI-Powered Smart Environmental Monitoring & Health Impact Dashboard

---

## 1. Design Philosophy & Theme: *"Soft Slate & Botanical Sage"*

To balance **clinical trustworthiness** with a **calm, soothing everyday experience**, the UI uses a modern, low-glare Nordic/Botanical aesthetic. It avoids harsh pure blacks and blinding whites, relying instead on soft atmospheric neutrals, gentle elevation, and restrained semantic accents.

### 1.1 Color Palette (CSS Custom Properties)

```css
:root {
  /* Atmospheric Neutrals (Light Mode - Default) */
  --bg-canvas: #F4F6F5;          /* Soft mist-tinted alabaster */
  --bg-surface: #FFFFFF;         /* Clean card surface */
  --bg-surface-subtle: #EDF2F0;  /* Hover states, nested panels, technical drawers */
  --border-subtle: #DCE4E0;      /* Soft hairlines */

  /* Typography */
  --text-primary: #1E2926;       /* Deep forest charcoal (high contrast, softer than #000) */
  --text-secondary: #52635E;     /* Muted slate-green for labels & metadata */
  --text-muted: #84948F;         /* Timestamps, disabled states */

  /* Brand Accent */
  --accent-primary: #3B7A6C;     /* Soothing botanical teal-sage */
  --accent-primary-hover: #2E6256;
  --accent-soft: #E3F0EC;        /* Active nav pills, subtle highlights */

  /* Restrained Semantic Status Colors (Always pair with Icon + Text) */
  --status-normal-bg: #E6F4EE;
  --status-normal-text: #1F6E4F;
  --status-normal-border: #B8E0CE;

  --status-warning-bg: #FEF5E6;
  --status-warning-text: #9A5B13;
  --status-warning-border: #F5D5A3;

  --status-critical-bg: #FCECEB;
  --status-critical-text: #A82824;
  --status-critical-border: #F2B8B5;

  --status-unknown-bg: #EEF1F2;
  --status-unknown-text: #5A666B;
  --status-unknown-border: #CFD6D9;

  /* Elevation & Radius */
  --radius-card: 16px;
  --radius-pill: 9999px;
  --radius-control: 10px;
  --shadow-card: 0 4px 20px -2px rgba(30, 41, 38, 0.05), 0 1px 3px rgba(30, 41, 38, 0.03);
  --shadow-hover: 0 8px 28px -4px rgba(30, 41, 38, 0.08);
}
```

### 1.2 Typography
- **UI & Headings:** `Plus Jakarta Sans` (or `Inter`) — geometric, friendly, and highly legible at small sizes.
- **Sensor Values, Units, Timestamps & Raw ADC:** `JetBrains Mono` (with `font-variant-numeric: tabular-nums`) so live-updating numbers never jitter horizontally.

### 1.3 Visual & Accessibility Rules
- **Never rely on color alone:** Every status badge must include an **icon + concise text label** (e.g., `● Online`, `▲ Warning`, `■ Offline`).
- **Distinguish data types visually:**
  - *Measured values* (BME280/DHT11): Solid crisp typography.
  - *Raw uncalibrated signals* (MQ-7/MQ-135): Tagged with a subtle monospace `RAW ADC` pill.
  - *AI interpretations*: Styled with a soft botanical tint (`--accent-soft`) and a subtle sparkle/advisor icon to clearly separate AI guidance from hardware measurements.
- **Zero horizontal scroll on mobile:** All grids collapse cleanly to single-column stacks below `768px`.

---

## 2. Tech Stack & Project Structure

Aligned with the backend specification (FastAPI + SQLite), the frontend is built with lightweight, zero-bloat web technologies:

- **Core:** Semantic HTML5, Modern CSS3 (Grid, Flexbox, CSS Variables), Vanilla ES6+ JavaScript (ES Modules).
- **Charts:** `Chart.js` (with `chartjs-adapter-date-fns` for accurate time-series gaps and tooltips).
- **Icons:** `Lucide Icons` (thin, clean 1.75px stroke icons matching the soothing aesthetic).

### Recommended Directory Structure
```text
frontend/
├── index.html                  # App shell (Sidebar, Header, Main View Container)
├── assets/
│   └── logo.svg                # Minimalist leaf/pulse icon
├── css/
│   ├── tokens.css              # Color palette, typography, spacing, shadows
│   ├── layout.css              # Sidebar, header, responsive grid, mobile drawer
│   ├── components.css          # Cards, badges, tables, modals, safety banners
│   └── pages.css               # Page-specific refinements
└── js/
    ├── app.js                  # Router, global state, polling manager
    ├── api.js                  # Fetch wrapper for FastAPI endpoints
    ├── utils/
    │   ├── formatters.js       # Units, timestamps, "No data" guards
    │   └── validators.js       # Payload plausibility & staleness checks
    ├── components/
    │   ├── header.js           # Connection status, clock, notification bell
    │   ├── sensorCard.js       # Reusable card with trend & honesty labels
    │   └── chartBuilder.js     # Chart.js wrapper with gap & alert-marker support
    └── views/
        ├── overview.js
        ├── liveMonitoring.js
        ├── analytics.js
        ├── aiAdvisor.js
        ├── alerts.js
        ├── history.js
        ├── deviceHealth.js
        └── settings.js
```

---

## 3. Non-Negotiable Safety & Data-Honesty UI Rules

These rules must be enforced at the UI component level:

1. **Persistent Prototype Disclaimer:** A subtle, non-intrusive footer or collapsible top info bar on every view stating:
   > *Educational prototype — not a certified medical device or life-safety CO alarm. For CO safety, use a certified alarm. If symptoms occur, move to fresh air immediately.*
2. **No Zero-Substitution:** If a sensor reading is `null`, `undefined`, or stale, **never display `0`**. Render `No data` or `Unavailable` in `--text-muted` with a `--status-unknown` badge.
3. **MQ-7 Honesty Rule:**
   - If `calibrated === false`, display `Raw sensor reading — not CO ppm`.
   - **Never** render a green "CO Safe" badge based on raw ADC.
4. **MQ-135 Honesty Rule:**
   - Explicitly label as `Broad air-response sensor (Not AQI / Not a specific gas)`.
5. **No Silent Averaging (DHT11 vs. BME280):**
   - Always display DHT11 and BME280 separately with their source labels.
   - If `|DHT11 - BME280| > configured_tolerance`, render an amber **Sensor Disagreement** callout advising the user to check placement, wiring, or calibration.
6. **Zero Frontend Secrets:** Never store or expose AI API keys, Telegram tokens, or device secrets in frontend code.

---

## 4. Global App Shell

### 4.1 Sidebar Navigation (Collapsible on Mobile)
1. **Overview** *(LayoutDashboard icon)*
2. **Live Monitoring** *(Activity icon)*
3. **Environmental Analytics** *(LineChart icon)*
4. **AI Health Impact Advisor** *(Sparkles / Stethoscope-free ShieldInfo icon)*
5. **Alerts Centre** *(Bell icon + unread count badge)*
6. **History & Reports** *(FileSpreadsheet icon)*
7. **Device & Sensor Health** *(Cpu icon)*
8. **Settings** *(SlidersHorizontal icon)*

### 4.2 Global Header
- **Left:** Mobile menu toggle, Project Logo & Name, Device selector/ID pill (`esp32-environment-01`).
- **Right:**
  - Connection status pill (`Online` / `Offline` / `Reconnecting`).
  - Last data received timestamp (relative + exact on hover).
  - Wi-Fi RSSI indicator (if provided).
  - Notification bell (opens slide-over recent alerts drawer).
  - Consistent timezone-aware date/time display.

---

## 5. Page-by-Page Frontend Specifications

### 5.1 Overview Page
- **Top Status Strip:** 4 compact horizontal KPI pills (ESP32 Status, Last Update, Sensors Online `X/4`, Active Alerts).
- **Sensor Summary Grid (Responsive 2–3 columns):**
  - **Temperature Card:** Primary value (`°C`), source badge (`BME280` or `DHT11`), trend arrow vs. previous window, status pill.
  - **Humidity Card:** Primary value (`% RH`), source badge, trend arrow, status pill.
  - **Atmospheric Pressure Card:** `BME280` value (`hPa`), trend arrow, status pill.
  - **MQ-135 Air Response Card:** Raw ADC value + baseline delta (if established) + explicit *broad gas-response* caption.
  - **MQ-7 CO-Related Card:** Raw ADC value + explicit *"Raw sensor reading — not CO ppm"* caption (neutral slate styling, never green "Safe").
- **Bottom Split (2 columns on desktop):**
  - **AI Summary Card:** Soft teal-tinted card showing latest overall assessment badge (`Normal` / `Attention` / `Potential concern` / `Insufficient data`), short summary, data window, timestamp, and *"View Full Report →"* button.
  - **Active Alerts Card:** Compact list of active alerts with severity icon, sensor name, time, and quick action.

### 5.2 Live Monitoring Page
- **Controls Bar:** Auto-refresh indicator (e.g., *Updating every 5s*), Manual Refresh button, and a **Stale Data Banner** that automatically appears if no payload arrives within the configured timeout.
- **DHT11 vs. BME280 Comparison Panel:** Side-by-side cards for Temperature and Humidity showing both sensors explicitly, plus an automatic **Disagreement Notice** if readings diverge beyond tolerance.
- **Sensor Detail Cards:** Latest value, unit, freshness timer (*"12s ago"*), status badge (`Online`, `Offline`, `Stale`, `Error`, `Not Calibrated`), and an expandable **"Technical Details"** accordion showing raw payload values.

### 5.3 Environmental Analytics Page
- **Time-Range Selector:** Segmented control (`1h`, `6h`, `24h`, `7d`, `Custom Range`) + optional "Compare with previous period" toggle.
- **Exposure Duration & Persistence Card:** Displays start time of any active unusual trend, current duration, min/max/avg, and an explicit note: *"Tracks environmental condition duration, not personal exposure or inhaled dose."*
- **5 Time-Series Charts (Chart.js):**
  1. Temperature (`DHT11` & `BME280` as distinct colored lines).
  2. Humidity (`DHT11` & `BME280` as distinct lines).
  3. Atmospheric Pressure (`BME280` in `hPa`).
  4. MQ-135 Response (`Raw ADC` explicitly on Y-axis).
  5. MQ-7 Response (`Raw ADC` explicitly on Y-axis).
- **Chart Behavior:**
  - `spanGaps: false` so missing data shows clean breaks instead of misleading straight lines.
  - Vertical dashed annotations for recorded alert events.
  - Rich tooltips showing exact timestamp, value, unit, and sensor source.

### 5.4 AI Health Impact Advisor Page
- **Header Action Bar:** *"Request New Analysis"* button (with loading skeleton state), last generated timestamp, data window badge, and AI model identifier.
- **Structured Report Layout (Card-based, easy to scan):**
  1. **Overall Assessment Banner:** Status badge + *"Informational assessment — not a medical diagnosis"*.
  2. **What Was Observed:** Bulleted list of actual sensor readings & trends used.
  3. **Possible Environmental Explanations:** Cautious language clearly separated from facts.
  4. **Potential Health Implications & Vulnerable Groups:** Two-column card highlighting general evidence-based context and sensitive groups (children, older adults, asthma/heart/lung conditions).
  5. **Recommended Actions:** Clear, numbered, practical steps.
  6. **Confidence & Limitations Callout:** Soft amber/slate box displaying `Confidence: High / Medium / Low / Insufficient data` and listing uncalibrated, stale, or nonspecific sensors.

### 5.5 Alerts Centre Page
- **Filter Bar:** Filter by Severity (`Critical`, `Warning`, `Informational`) and Status (`New`, `Acknowledged`, `Resolved`, `False/Invalid`).
- **Alert Cards/Rows:** Alert ID, severity badge + icon, title, triggering sensor, measured value & unit, rule/threshold (tagged *Prototype Rule* if applicable), timestamp, recommended action, and **Acknowledge** / **Resolve** buttons.

### 5.6 History & Reports Page
- **Tabs:** `Sensor Data Table` | `Alert History` | `Past AI Reports`.
- **Filters & Actions:** Date range picker, sensor dropdown, **Export CSV** button (`GET /api/v1/export/csv`), and optional **Print / Save PDF** view (`@media print` stylesheet).
- **Data Table:** Clean, paginated table retaining timestamp, sensor source, value, unit, and quality status.

### 5.7 Device & Sensor Health Page
- **ESP32 Diagnostics Card:** Online/Offline status, Last Heartbeat, Last Upload, Wi-Fi RSSI (with signal bars), Uptime, Firmware Version.
- **Hardware Status Grid:** Individual health cards for `DHT11`, `BME280` (showing I2C address `0x76` / `0x77`), `MQ-7`, and `MQ-135` showing warm-up/calibration state and latest error messages.

### 5.8 Settings Page
- **Grouped Form Sections:**
  - *Device & Polling:* Device name, collection interval, dashboard refresh interval, timezone/date format.
  - *Thresholds & Baselines:* Environmental warning thresholds (with units), DHT11/BME280 disagreement tolerance, MQ baseline configuration.
  - *Notifications & AI:* Alert cooldown, browser notification permission toggle, AI analysis schedule.
- **Security Note:** AI provider/API keys are managed strictly on the backend and are not displayed or editable in the browser.

---

## 6. API Integration & State Management

### 6.1 Endpoint Mapping (`js/api.js`)
| Feature | Method & Endpoint | Frontend Behavior |
| :--- | :--- | :--- |
| Latest Data | `GET /api/v1/readings/latest` | Polled on configured interval; updates Overview & Live views without page reload. |
| Historical Data | `GET /api/v1/readings/history` | Called on Analytics range change & History table filters. |
| Device Health | `GET /api/v1/device/status` | Polled for global header status & Device Health page. |
| Alerts | `GET /api/v1/alerts` | Polled for header badge & Alerts Centre. |
| Alert Actions | `POST /api/v1/alerts/{id}/acknowledge` <br> `POST /api/v1/alerts/{id}/resolve` | Optimistic UI update with rollback on error. |
| AI Analysis | `POST /api/v1/ai/analyze` <br> `GET /api/v1/ai/reports` | Manual trigger + historical report list. |
| Settings | `GET /api/v1/settings` <br> `PUT /api/v1/settings` | Hydrates Settings form; shows toast confirmation on save. |
| Data Export | `GET /api/v1/export/csv` | Triggers browser file download with active filter query params. |

### 6.2 Offline & Error Resilience
- If the backend is unreachable, the global header switches to **Offline / Reconnecting** and displays a non-blocking banner.
- Rule-based alerts and live sensor cards remain fully functional even if the AI service returns an error or times out.

---

## 7. Frontend Development Checklist

- [ ] **Theme & Shell:** Implement `tokens.css`, responsive sidebar/mobile drawer, and global header with live clock and connection status.
- [ ] **Safety Guardrails:** Add persistent prototype disclaimer, `No data` fallback formatter, and MQ-7/MQ-135 honest labeling.
- [ ] **Overview & Live Views:** Build sensor cards with tabular monospace numbers, trend arrows, and DHT11 vs. BME280 disagreement detection.
- [ ] **Analytics:** Integrate `Chart.js` with `spanGaps: false`, custom tooltips, and alert markers.
- [ ] **AI Advisor:** Build structured report view separating observations, explanations, limitations, and confidence.
- [ ] **Alerts & History:** Implement acknowledge/resolve actions, filterable tables, and CSV export.
- [ ] **Device Health & Settings:** Build ESP32 diagnostic cards and validated settings forms (no secrets in frontend).
- [ ] **QA Testing:** Verify mobile responsiveness (360px+), stale data handling, backend-offline state, and AI-failure fallback.