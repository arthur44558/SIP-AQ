# Production Frontend Architecture & Design Specification
## Smart Air Quality Monitoring, Analytics & AI Insights Dashboard

---

## 1. Product Vision & UX Direction

This frontend is engineered as a **production-grade, real-time air quality and environmental monitoring platform**. Its visual language is **calm, stylish, and unobtrusive during normal operation**, but **unmistakable and immediate** when environmental readings approach dangerous levels around a person.

### Core Product Pillars
1. **Real-Time Environmental Awareness:** Instant visibility into air quality, temperature, humidity, pressure, and gas-sensor responses with live streaming updates.
2. **Danger & Alarm Escalation:** Multi-sensory alerting (visual, browser push, optional audio chime) when readings approach or cross hazardous thresholds.
3. **Deep Analytics:** Interactive, zoomable time-series charts with anomaly markers, baseline comparisons, and exportable reports.
4. **AI-Powered Insights:** Clean, scannable AI-generated explanations of environmental trends, potential causes, and practical precautions via a secure backend AI API.

---

## 2. Production Tech Stack

Move away from static vanilla scripts to a maintainable, type-safe, high-performance frontend stack:

| Layer | Technology | Why |
| :--- | :--- | :--- |
| **Framework** | **React 19 + TypeScript (Vite)** | Strict type safety for sensor payloads, fast HMR, tiny production bundle. |
| **Styling** | **Tailwind CSS v4 + CSS Variables** | Rapid, consistent design tokens, seamless Light/Dark mode switching. |
| **UI Primitives** | **Radix UI / shadcn/ui** | Accessible modals, drawers, tooltips, and dropdowns out of the box. |
| **Server State** | **TanStack Query (React Query)** | Caching, background refetching, pagination, and retry logic for REST APIs. |
| **Real-Time State** | **WebSockets (or SSE) + Zustand** | Sub-second live sensor updates and instant alarm triggers without page reloads. |
| **Data Visualization** | **Apache ECharts** (or **Recharts**) | Smooth real-time streaming charts, zoom/brush controls, gap handling, and alert annotations. |
| **Motion & Icons** | **Framer Motion + Lucide Icons** | Subtle, soothing transitions and crisp 1.75px stroke iconography. |

---

## 3. Soothing & Stylish Theme System: *"Nordic Mist & Deep Eucalyptus"*

Designed for **zero eye strain** during long monitoring sessions, with both a **Soft Light Mode** (daytime) and a **Deep Slate Dark Mode** (24/7 monitoring).

### 3.1 Color Tokens

```css
:root {
  /* Light Mode — Calm, Airy, Editorial */
  --bg-app: #F3F6F5;
  --bg-card: #FFFFFF;
  --bg-card-elevated: #F8FAF9;
  --border-subtle: rgba(24, 39, 34, 0.08);

  --text-primary: #14221E;
  --text-secondary: #516660;
  --text-muted: #829690;

  /* Brand Accent — Sophisticated Eucalyptus Teal */
  --accent: #2D7A6E;
  --accent-hover: #226056;
  --accent-soft: rgba(45, 122, 110, 0.10);

  /* Semantic Status (Always paired with Icon + Label) */
  --safe: #1F8A5B;
  --safe-bg: rgba(31, 138, 91, 0.10);

  --warning: #D97706;
  --warning-bg: rgba(217, 119, 6, 0.12);

  --danger: #DC2626;
  --danger-bg: rgba(220, 38, 38, 0.12);

  --offline: #64748B;
  --offline-bg: rgba(100, 116, 139, 0.12);
}

[data-theme="dark"] {
  /* Dark Mode — Deep Atmospheric Slate */
  --bg-app: #0E1514;
  --bg-card: #151F1D;
  --bg-card-elevated: #1C2926;
  --border-subtle: rgba(230, 244, 240, 0.08);

  --text-primary: #ECF3F1;
  --text-secondary: #9BB0AA;
  --text-muted: #647A74;

  --accent: #45A898;
  --accent-soft: rgba(69, 168, 152, 0.14);
}
```

### 3.2 Typography & Layout Polish
- **Display & UI Font:** `Plus Jakarta Sans` — clean, modern, and refined.
- **Metrics & Timestamps:** `JetBrains Mono` with `font-variant-numeric: tabular-nums` so live numbers never shift width.
- **Bento-Grid Architecture:** Rounded `20px` cards, soft ambient shadows, subtle `1px` borders, and generous whitespace (`24px` card padding) so dense telemetry feels effortless to read.

---

## 4. Danger & Alarm System (High-Priority UX)

When sensor values approach or cross dangerous thresholds for human surroundings, the UI must shift cleanly from **soothing** to **actionable urgency**:

1. **Ambient Danger Banner:** A sticky, high-contrast red banner slides into the top of the viewport displaying:
   - Exact triggering sensor and live reading (e.g., `MQ-7 Spike: 2,840 ADC` or `Temperature: 41.2 °C`).
   - Clear, immediate human-safety action (e.g., *"Ventilate the area immediately and move to fresh air."*).
   - Quick buttons: **Acknowledge Alarm** and **View Live Sensor**.
2. **Multi-Channel Browser Alerts:**
   - **Web Notifications API:** Fires a desktop/mobile OS notification even if the tab is in the background.
   - **Optional Web Audio Chime:** A clean, non-jarring but unmistakable alert tone (with a mute/acknowledge toggle).
3. **Independent of AI:** Rule-based alarms trigger immediately from the backend WebSocket stream—never waiting for the AI API to respond.
4. **Honest Sensor Guardrails:**
   - Raw MQ-7 / MQ-135 values are clearly tagged (`Raw ADC` or `Relative Index`) unless calibrated.
   - Missing or stale sensors display `Unavailable` / `Stale`—never `0`.
   - A subtle, clean footer note clarifies that the system does not replace a certified medical device or standalone CO alarm.

---

## 5. Application Architecture & Pages

### 5.1 Project Folder Structure
```text
src/
├── api/
│   ├── client.ts             # Axios/Fetch instance with auth & error interceptors
│   ├── endpoints.ts          # Typed REST calls (/readings, /alerts, /ai, /settings)
│   └── socket.ts             # Auto-reconnecting WebSocket manager
├── components/
│   ├── layout/               # AppShell, CollapsibleSidebar, TopBar, DangerBanner
│   ├── telemetry/            # BentoMetricCard, LiveSparkline, SensorComparisonCard
│   ├── charts/               # TimeSeriesChart, ExposureTimeline
│   ├── alerts/               # AlarmModal, AlertDrawer, AlertRow
│   └── ai/                   # AIInsightCard, AIReportDrawer
├── features/
│   ├── overview/             # Main Bento Dashboard
│   ├── analytics/            # Deep historical charts & CSV/PDF export
│   ├── ai-insights/          # Full AI Advisor & report history
│   ├── alerts/               # Alert center, rules & acknowledgement
│   ├── devices/              # ESP32 health, Wi-Fi RSSI, sensor calibration status
│   └── settings/             # Thresholds, notifications, theme, polling
├── store/
│   └── useTelemetryStore.ts  # Zustand store for live readings & active alarms
└── types/
    └── telemetry.ts          # Strict TypeScript interfaces for ESP32 & AI payloads
```

### 5.2 Key Views

#### 1. Overview (Bento-Grid Command Center)
- **Hero Air Status Card:** Large, calm visual summary of current room conditions, device online status, and active alarm count.
- **Live Telemetry Cards (with inline micro-sparklines):**
  - **Temperature (`°C`)** & **Humidity (`% RH`)** — showing BME280 primary with a subtle comparison badge if DHT11 disagrees beyond tolerance.
  - **Atmospheric Pressure (`hPa`)** — BME280 trend.
  - **Air Quality Response (`MQ-135`)** — live value + baseline delta bar.
  - **CO-Related Sensor (`MQ-7`)** — live value + calibration status pill.
- **AI Snapshot Widget:** A sleek eucalyptus-tinted card displaying the latest AI summary, confidence level, and a *"Generate Fresh Insight"* button.

#### 2. Analytics & Trends
- **Interactive Time-Series:** Selectable ranges (`1H`, `6H`, `24H`, `7D`, `Custom`) with crosshair tooltips, zoom/pan, and automatic gap breaks (`connectNulls: false`) for offline periods.
- **Alert Markers:** Vertical markers on the chart showing exactly when an alarm fired.
- **Persistence & Duration Strip:** Tracks how long an unusual reading has lasted (start time, duration, peak, average).
- **One-Click Export:** Download filtered datasets as **CSV** or print a clean **PDF Report**.

#### 3. AI Insights Studio
- **On-Demand & Scheduled Analysis:** Calls `POST /api/v1/ai/analyze` securely through the backend (zero API keys in frontend).
- **Structured, Scannable Output:**
  - **Status & Summary** (e.g., *Normal*, *Attention*, *Potential Concern*).
  - **Key Observations** (facts from sensor data & trends).
  - **Possible Causes & Context** (clear, cautious reasoning).
  - **Recommended Actions** (actionable checklist for the user).
  - **Confidence & Sensor Limitations** (transparently notes uncalibrated or stale sensors).

#### 4. Alerts & Alarm Centre
- Real-time feed of **Critical**, **Warning**, and **Info** events.
- Filter by status (`Active`, `Acknowledged`, `Resolved`).
- One-click **Acknowledge / Resolve** with audit timestamps.

#### 5. Device Health & Settings
- **Hardware Diagnostics:** ESP32 uptime, Wi-Fi RSSI signal strength, firmware version, I2C address (`0x76`/`0x77`), and per-sensor health (`Online`, `Stale`, `Warming Up`, `Error`).
- **Configuration:** Custom warning/danger thresholds, alert cooldowns, browser notification permissions, and Light/Dark theme toggle.

---

## 6. Production Quality Checklist

- [ ] **Real-Time Resilience:** Automatic WebSocket reconnect with exponential backoff + visual `"Reconnecting..."` indicator.
- [ ] **Zero Layout Shift:** Skeleton loaders for initial fetch; `tabular-nums` for live telemetry.
- [ ] **Responsive Design:** Full desktop bento-grid collapsing smoothly to a single-column mobile experience with a bottom navigation bar or slide-out drawer.
- [ ] **Security:** All AI API keys and notification secrets stay strictly on the FastAPI backend; frontend communicates over HTTPS/WSS with token authentication.
- [ ] **Performance:** Chart data downsampling for 7-day+ ranges to maintain 60fps scrolling and zooming.