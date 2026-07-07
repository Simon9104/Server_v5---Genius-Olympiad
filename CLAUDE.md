# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

GreenIOT is a greenhouse-monitoring IoT system built for the Genius Olympiad 2026 (Simon Onderisin). Three Raspberry Pi Pico W devices (one per greenhouse environment — Semi-Closed, Fully-Closed, Free Planting) report humidity, temperature, door/pump state, and RAM usage to a Python server, which relays data to ThingSpeak, backs it up to CSV, and serves a JSON API consumed by a web dashboard and a React Native mobile app.

There is no build system, package manager lockstep, or CI — this is a small, single-maintainer embedded/IoT project. Each subdirectory is close to self-contained; there is no shared code layer between the Python server, the Pico firmware, the web site, and the mobile app, so data contracts (the line protocol and JSON shapes) are the only thing keeping them in sync.

## Repository layout — three parallel generations

- **`server/`, `pico/`, `site/`** — the **v5** (current/root) system: LAN-only, no cloud dependency beyond ThingSpeak.
- **`v6/`** — a **superset of v5** that adds optional Netlify cloud sync (`v6/server/server.py`, `v6/netlify/functions/`, `v6/site/`). It is not a replacement; it's a separate deployable copy with its own `server.py`/`site/` that duplicates v5's logic and layers Netlify sync on top (feature-flagged via env vars — falls back to pure v5 behavior if unset).
- **`windows/`** and **`mobile/`** are clients/launchers for the root (`server/`) version, not `v6/`.

When asked to change server or dashboard behavior, check whether the fix belongs in `server/` + `site/` only, or must be mirrored into `v6/server/` + `v6/site/` (diff the two `server.py` files first — `v6/server/server.py` is v5's `server.py` plus a `netlify_sync()` task and env-driven config block).

## Running things

No test suite or linter is configured in this repo — verification is manual (run the server, hit the endpoints, watch the console log / dashboard).

```bash
# WiFi-mode server (LAN, requires Picos on the same network)
pip install aiohttp pyserial
python3 server/server.py

# Serial/USB demo mode (no WiFi needed, single Pico over USB)
python3 server/serial_server.py            # auto-detects COM port
python3 server/serial_server.py COM3       # or specify explicitly (Windows)
python3 server/serial_server.py /dev/ttyACM0   # Linux

# v6 (adds Netlify cloud sync — optional, disabled unless env vars are set)
export GREENIOT_NETLIFY_URL=https://yoursite.netlify.app
export GREENIOT_TOKEN=your-secret-token
cd v6/server && pip install aiohttp && python server.py

# Windows GUI launcher (wraps server.py / serial_server.py with Start/Stop + log view)
python windows/greeniot_launcher.py
cd windows && build_exe.bat        # PyInstaller standalone .exe

# Mobile app (Expo/React Native)
cd mobile && npm install
npx expo start                     # scan QR with Expo Go
eas build -p android --profile preview
eas build -p ios --profile preview     # requires Apple Developer Team ID

# Manual door-control integration test against a Pico over USB
python tools/simulate_door.py COM5
python tools/simulate_door.py /dev/ttyACM0

# Web dashboard — just open in a browser, or serve via Netlify
open site/index.html
```

Pico firmware (`pico/main.py` or `pico/serial_main.py`) is flashed directly onto the device as `main.py` via Thonny/`mpremote` — there's no build step, it's plain MicroPython.

## The data contract (the thing that must stay consistent everywhere)

Pico ↔ server communication is a plain-text `KEY:VALUE` line protocol, one field per line, terminated by a `---` line:

```
HM1:65.5
TP1:22.3
DRRS1:1
PS1:0
RAM1:45.2
---
```

Prefixes are numbered by Pico id (1/2/3): `HM`=humidity %, `TP`=temperature °C, `DRRS`=door/relay status (0/1), `PS`=pump status (0/1), `RAM`=device RAM usage %. Door override commands sent *back* to the Pico (serial mode) use `DOOR{id}:1|0|A` (open/close/auto).

This protocol is parsed independently in `server/server.py` (`_PREFIX_MAP`/`parse_line`), `server/serial_server.py`, and `v6/server/server.py` — and produced independently by `pico/main.py` and `pico/serial_main.py`. If you add/rename a sensor field, update the prefix map, the Pico firmware `print()`/TCP-send calls, the CSV column list, the JSON payload built in `api_data`, and the frontend (`site/js/app.js`, `mobile/src/utils/api.js`) together — nothing enforces this automatically.

The HTTP JSON API (port 8080, CORS-open) is the second contract, consumed by both `site/js/app.js` and the mobile app's `src/utils/api.js`:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/data` | live readings for all 3 Picos |
| POST | `/door` | set door override `{pico, value}` (`value`: `1`=open, `0`=close, `null`=auto) |
| GET | `/cmd/{pico_id}` | current door override for a Pico (polled by the Pico itself over WiFi) |
| GET | `/alerts` | last 100 ThingSpeak/sync failure events |
| GET | `/status` | uptime/start time/mode |
| GET | `/ports` | available COM ports (serial mode only) |

v6 mirrors this under `/api/*` via Netlify Functions (`v6/netlify/functions/{data,door,alerts,status,update}.js`), backed by Netlify Blobs (single key `"latest"`); write endpoints there require an `x-greeniot-token` header matching `GREENIOT_TOKEN`.

## Server architecture (`server/server.py`, mirrored in `serial_server.py` / `v6/server/server.py`)

A single `asyncio.TaskGroup` in `main()` runs everything concurrently against module-level, in-memory `state`/`door_override`/`alert_log`/`backup_rows` dicts/deques (no database, no locks — single-threaded asyncio, so this is safe as long as tasks don't `await` mid-mutation):

- `api_server()` — aiohttp HTTP API on `:8080`.
- `data_recv()` (WiFi) / serial read loop (serial mode) — accepts raw sensor lines, continuous.
- `data_send()` — pushes to 4 ThingSpeak channels every `INTERVAL_THINGSPEAK` (120s), with retry/backoff (`http_get`, 3 attempts, 2/4/8s).
- `backup_data()` — appends a row to `backup_data_server.csv` every `INTERVAL_BACKUP` (600s); the in-memory `backup_rows` deque is capped at `MAX_BACKUP_ROWS` (1440, ~10 days) and is reloaded from the CSV on startup so restarts don't lose history.
- `ping_pico()` (×3, WiFi mode only) — ICMP-pings each Pico IP hourly and logs online/offline.
- `netlify_sync()` (v6 only) — POSTs the same `/data` payload to `{NETLIFY_URL}/api/update` every 120s; no-ops if `GREENIOT_NETLIFY_URL`/`GREENIOT_TOKEN` aren't set.

`door_override` is persistent (not cleared after read) — the Pico polls `/cmd/{id}` every 5s and applies whatever is currently set until a new `POST /door` changes it.

ThingSpeak channel keys and Pico IP addresses are hardcoded constants at the top of `server.py` (`TS_KEYS`, `PICO_IPS`) — despite `server/config.py` being gitignored, no code currently reads from it; treat the constants block as the actual source of truth when changing device IPs or channel keys.

## Pico firmware (`pico/`)

`main.py` (WiFi) and `serial_main.py` (USB serial) implement the same sensor/door/pump logic over different transports; `PICO_ID` (1/2/3) at the top of each selects which greenhouse it reports as and must be changed per physical device before flashing. Sensors: SCD4X over I2C (temperature; GP16/GP17), analog humidity on ADC GP27, door servo on PWM GP1, pump relay on GP15. The SCD4X init is wrapped in fault tolerance — if the sensor isn't detected, the Pico continues running with `scd_ok = False` and skips temperature/door logic rather than crashing. Door angle convention: 170°=open, 70°=close (keep `main.py` and `serial_main.py` in sync — see git history for a bug where they drifted).

## Frontend (`site/`, `v6/site/`)

Vanilla HTML/CSS/JS, no framework/bundler — `site/js/app.js` polls `/data`, `/status`, `/alerts` every 5s via `fetch` with `AbortSignal.timeout`. `v6/site/js/app.js` additionally has a Local/Cloud toggle that repoints fetches at a Netlify URL's `/api/*` functions instead of `http://{host}:8080/*`.

## Mobile app (`mobile/`)

Expo SDK 51 / React Native 0.74 (pinned — do not bump casually, see git history for Kotlin version mismatches this caused). Structure: `src/screens/` (Dashboard, Alerts, Settings), `src/components/` (PicoCard, DoorControls, SensorBar, AlertItem), `src/hooks/usePolling.js`, `src/utils/api.js` + `notifications.js` (background fetch + local notifications), `src/navigation/AppNavigator.js`. Server IP is configured at runtime in the Settings screen (port 8080 assumed), not at build time.

## Conventions worth knowing

- No linter/formatter/type checker is configured anywhere in the repo — match the existing style in the file you're editing (Python: no type hints beyond simple annotations already present; comment-banner sections `# ── Title ──…`).
- Server state uses parallel arrays indexed `0..2` for Pico 1..3 everywhere (`state['hm'][0]` = Pico 1's humidity) — the API layer converts to 1-based `id` only at the JSON boundary.
- CSV/backup files, `*.pyc`, `__pycache__/`, and `server/config.py` are gitignored — don't commit generated backup data or local secrets.
