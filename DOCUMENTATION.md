# EleGuard AI — Complete Project Documentation

---

## 1. Overview

**EleGuard AI** is a real-time Human–Elephant Conflict (HEC) early-warning system. It combines **AI-based computer vision**, **IoT sensor nodes**, and a **web dashboard** to detect elephants near forest–village boundaries, assess threat level, and trigger alerts (siren/buzzer/LED/email) *before* elephants reach human settlements.

> **Problem:** HEC causes deaths on both sides near forest boundaries. Existing methods react too late — no timely detection, no graded warning.
>
> **Solution:** EleGuard AI watches camera feeds continuously, tracks elephant movement zone-by-zone toward the village, fuses multiple danger signals into a single risk score, and activates escalating warnings automatically.

---

## 2. System Architecture

```
┌─────────────────────┐      ┌──────────────────────────┐      ┌──────────────────┐
│  DETECTION ENGINE    │      │  FASTAPI BACKEND          │      │ REACT DASHBOARD  │
│  detect_and_send.py │─────▶│  main.py  (:8000)         │◀────▶│ App.jsx (:5173)  │
│  YOLO11 + ByteTrack │ JSON │  Risk engine v2           │ poll │ Live map/video   │
│  RTSP/webcam/file   │ JPEG │  Alerts · Commands        │ 1 s  │ Analytics/Alerts │
└─────────────────────┘      ┴───────────▲──────────────┘      └──────────────────┘
                                         │ sensors ▲ commands
                             ┌───────────┴───────────┐
                             │  IoT NODE SIMULATOR    │
                             │  simulator.py          │
                             │  (real ESP32 later)    │
                             └───────────────────────┘
```

Four components communicate over HTTP/JSON:

| Component | File | Role |
|---|---|---|
| Detection engine | `detect_and_send.py` | YOLOv11 object detection + multi-elephant tracking; streams annotated video |
| Backend server | `main.py` | Risk assessment, alerting, persistence, all REST APIs (v2.1.0) |
| IoT node simulator | `simulator.py` | Emulates ESP32 field nodes posting vibration/motion/temperature/battery; executes actuator commands |
| Dashboard | `App.jsx` + `App.css` | Operator UI: live video, risk card, elephant map, analytics |

---

## 3. Detection Engine (`detect_and_send.py`)

### 3.1 Model & tracking

- **YOLO11n** (COCO-pretrained) via `ultralytics`, confidence threshold configurable (`DETECTOR_CONFIDENCE`, default 0.30).
- Processes **every Nth frame** (`PROCESS_EVERY_N_FRAMES=5`) for performance.
- **ByteTrack** (`persist=True`) assigns stable IDs so multiple elephants are tracked independently.

### 3.2 Classes detected

| Class ID | Meaning |
|---|---|
| 20 | Elephant |
| 0 | Human |
| {2, 3, 5, 7} | Vehicle (car, motorcycle, bus, truck) |

### 3.3 Movement classification

Each tracked elephant keeps its own rolling position history (6 samples). Comparing oldest vs newest displacement (threshold = 1.5 % of frame width):

- Horizontal/rightward → zone label (`MOVING`, `APPROACHING VILLAGE`, `NEAR VILLAGE`)
- Leftward/vertical away → `MOVING AWAY`
- Below threshold → `STATIONARY` (or `IN FOREST` while inside forest zone)

A priority map selects the **most dangerous elephant** to drive top-level fields (the one closest to village wins).

### 3.4 Zone system (x-fraction geography)

| X-position | Zone | Meaning |
|---|---|---|
| 0.00 – 0.44 | `IN FOREST` | Safe distance |
| 0.45 – 0.71 | `APPROACHING VILLAGE` | Warning stage |
| 0.72 – 1.00 | `NEAR VILLAGE` | Critical stage |

### 3.5 Field-readiness features

- **Configurable source**: `DETECTOR_VIDEO_SOURCE` accepts a demo file, an **RTSP URL** (live camera), or a webcam index.
- **Non-blocking streaming**: annotated frames are JPEG-encoded (640 px, quality 65) and uploaded on daemon threads — network lag can never stall detection.
- **Connection reuse**: single `requests.Session` with optional `X-API-Key` header.
- **Occlusion grace**: track histories survive 3 empty cycles before cleanup, preventing false `STATIONARY` labels after brief occlusions.

---

## 4. Backend Server (`main.py` v2.1.0)

### 4.1 Risk Engine v2 (core intelligence)

**Base score from primary movement** (unchanged legacy behavior):

| Movement label | Base score |
|---|---|
| No elephant | 10 |
| `MOVING AWAY` | 40 |
| `IN FOREST` | 45 |
| `STATIONARY` | 50 |
| `MOVING` | 55 |
| `APPROACHING VILLAGE` | 75 |
| `NEAR VILLAGE` | 95 |

**Then additive threat modifiers fuse additional signals:**

| Signal | Bonus | Rationale |
|---|---|---|
| Humans detected | +10 (+15 near village) | Human–elephant co-presence escalates conflict risk |
| Vehicles in corridor | +8 | Vehicle strikes / disturbance |
| Herd (≥3 elephants) | +10 | Larger herds = larger danger |
| Pair (2 elephants) | +5 | |
| Night hours (18:00–06:00) | +8 | Reduced visibility, higher encounter rate |

Score clamped to 0–100, then level derived from bands:

| Score band | Level | Recommended action |
|---|---|---|
| ≥ 85 | CRITICAL | ACTIVATE ALERT AND WARNING SYSTEM |
| ≥ 65 | HIGH | ACTIVATE WARNING |
| ≥ 35 | MEDIUM | MONITOR AREA |
| < 35 | LOW | NO ACTION REQUIRED |

*Example verified:* elephant approaching village (75) + 1 human nearby (+15) + pair (+5) + night (+8) = **103 → clamp 100 → CRITICAL**.

Every risk response includes plain-language `reasons[]`, an `explanation`, a `safe_route` suggestion, a bilingual (Tamil+English) `voice_alert` for CRITICAL/HIGH, and a **prediction**: trend, predicted zone in 30 s, and ETA-to-village seconds (linear extrapolation of recent positions).

### 4.2 Alerting pipeline

- `log_alert_if_needed()` records mode transitions with **anti-flap cooldowns** (8 s normal, CRITICAL logs once on entry, re-alert after 5 s) — prevents spam when labels flicker.
- On entering CRITICAL, an email alert is queued to a **background thread** (non-blocking) with a 60 s cooldown.
- Email credentials come **only from `.env`**; disabled by default. *(If you ever committed the old app password, revoke it in Google account settings: myaccount.google.com → Security → App passwords.)*

### 4.3 Actuator command loop (closed loop)

- `GET /api/commands` computes hardware commands from current risk:
  - `buzzer` — ON only at CRITICAL
  - `led` — ON at HIGH and CRITICAL
  - `siren` — ON only at CRITICAL (village warning system)
- Read-only, side-effect free — safe for hardware to poll continuously.
- IoT nodes poll it and physically respond, exactly like real firmware would.

### 4.4 Persistence (SQLite)

- Database `eleguard.db` (WAL mode, thread-safe lock): tables `detections`, `alerts`, `kv`.
- History auto-trimmed (300 detections / 200 alerts); false-alarm counter stored in `kv`.
- State **hydrated automatically on startup** — restarts lose nothing (verified by test).

### 4.5 API key protection

When `API_KEY` is set in `.env`, ingestion endpoints (`POST /api/detection`, `/api/sensors`, `/api/video-frame`) require header `X-API-Key`. Dashboard-only routes stay open so the existing UI keeps working.

---

## 5. API Reference

| Method & Path | Purpose |
|---|---|
| `GET /` | Health check, version |
| `POST /api/sensors` | Receive IoT node data (multi-node aware) 🔒 |
| `GET /api/sensors` | Latest sensor reading + node health/power |
| `GET /api/nodes` | All registered nodes with ONLINE/OFFLINE status |
| `POST /api/detection` | Receive AI detection payload 🔒 |
| `GET /api/detection` | Latest detection state |
| `POST /api/video-frame` | Upload base64 JPEG frame 🔒 |
| `GET /api/video-feed` | MJPEG live stream for dashboard `<img>` |
| `GET /api/risk` | Full risk assessment (score, reasons, prediction, route…) |
| `GET /api/actuators` | Dashboard-facing status + alert logging side effect |
| `GET /api/commands` | **Hardware commands** (buzzer/led/siren) — read-only |
| `GET /api/alerts` | Last 20 alert events |
| `POST /api/alerts/false-alarm` | Operator marks false alarm (counter persisted) |
| `GET /api/detections/history` | Last 50 logged detections |
| `GET /api/analytics/heatmap` | 10-bin position histogram |
| `GET /api/analytics/stats` | Avg/max risk, peak hour, critical counts |
| `GET /api/sms-status` | Email-alert channel status |

🔒 = protected when `API_KEY` configured.

---

## 6. IoT Node Simulator (`simulator.py`)

Emulates an ESP32 node every 2 s:

- Fetches current detection state **once** per cycle and derives realistic telemetry — vibration/motion scale with threat (idle ≈ 0–8 Hz … NEAR VILLAGE ≈ 85–100), temperature rises with activity.
- **Battery model persisted to disk**: drains slowly, but **daytime solar recharge** trickles it back toward 100 %.
- **Polls `/api/commands`** and applies buzzer/led values to its payload — closing the actuator loop end-to-end.

Replace this script with real ESP32 firmware (same two endpoints) for field deployment:

1. Poll `GET /api/commands` → drive buzzer/LED/siren GPIO pins.
2. POST telemetry to `POST /api/sensors` with your `node_id`.

---

## 7. Dashboard (`App.jsx`)

React + Vite app polling all endpoints every second:

- **Live video** — annotated YOLO stream via MJPEG
- **Risk card** — score gauge, level color, reasons, recommended action
- **Elephant map** — forest/village zones with fading position trail (last 5 🐘 markers)
- **Per-elephant list** — individual IDs, movement, confidence
- **Prediction card** — trend arrow, zone in 30 s, ETA to village
- **Safe-route guidance** for villagers
- **Alert history** with false-alarm marking
- **Analytics** — heatmap strip, event stats
- **Multi-sensory alarms** — critical beeps (Web Audio), spoken voice alert (SpeechSynthesis, Tamil+English), browser notifications, offline indicator, dark/light theme

---

## 8. Installation & Running

```bash
pip install -r requirements.txt

# 1. Configure (optional — sensible defaults work out of the box)
copy .env.example .env      # add EMAIL_* creds and API_KEY if desired

# 2. Start backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# 3. Start IoT simulator (new terminal)
python simulator.py

# 4. Start AI detection (needs yolo11n.pt + elephant.mp4 in folder)
python detect_and_send.py

# 5. Dashboard — the repo ships App.jsx/App.css; scaffold a Vite React app:
npm create vite@latest frontend -- --template react
# place App.jsx/App.css inside src/, set API base, then:
npm install && npm run dev   # opens http://localhost:5173
```

**Key `.env` settings**:

| Variable | Purpose | Example |
|---|---|---|
| `DETECTOR_VIDEO_SOURCE` | Camera input | `elephant.mp4`, `rtsp://user:pass@cam/stream`, `0` |
| `API_KEY` | Protect ingestion endpoints | random string (empty = auth off) |
| `EMAIL_ENABLED` / `EMAIL_SENDER` / `EMAIL_APP_PASSWORD` / `EMAIL_RECIPIENT` | Email alerts on CRITICAL | Gmail app password flow |
| `DB_PATH` | SQLite database location | `eleguard.db` |
| `FOREST_LIMIT` / `VILLAGE_LIMIT` | Zone boundaries | `0.45` / `0.72` |
| `NIGHT_START_HOUR` / `NIGHT_END_HOUR` / `NIGHT_RISK_BONUS` | Night risk modifier | `18` / `6` / `8` |

---

## 9. Verification Performed

- ✅ All four Python files pass `py_compile`
- ✅ Live boot test: home, risk, commands, actuators, sms-status all correct
- ✅ Risk v2 fusion verified (75+15+5+8 → 100 CRITICAL with reasons)
- ✅ SQLite persistence verified across server restart
- ✅ Email disabled by default; no secrets in source

---

## 10. Known Limitations & Roadmap

| Limitation | Planned improvement |
|---|---|
| COCO-pretrained nano model (no elephant-specific training, weak at night) | Fine-tune YOLO11 on elephant datasets (e.g., night/IR images); code already supports custom weights via `DETECTOR_MODEL_PATH` |
| Single-camera 1D x-fraction geography | Multi-camera GPS/GIS mapping |
| Linear extrapolation prediction | Kalman filter / learned trajectory model |
| Email-only external alerting | GSM module (SIM800L) SMS blast, siren integration, multiple recipients |
| 1-second HTTP polling | WebSockets/SSE push |

---

## 11. Security Notes

1. **Never commit `.env`** — it is gitignored. The leaked Gmail app password that was previously hardcoded has been removed from source; revoke it at Google account settings if it was ever pushed publicly.
2. Set `API_KEY` before exposing the backend beyond localhost — otherwise anyone can POST fake elephant alerts.
3. `eleguard.db`, `battery_state.txt` are runtime artifacts and gitignored.
