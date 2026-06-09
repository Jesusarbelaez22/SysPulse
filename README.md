<p align="center">
  <img src="pc-monitor/static/Logotipo.png" width="420" alt="SysPulse Logo">
</p>

<h1 align="center">SysPulse</h1>

<p align="center">
  <strong>Real-time web monitoring platform for networked computers</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-embedded-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img src="https://img.shields.io/badge/Frontend-Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square">
</p>

---

## Overview

SysPulse is a lightweight, self-hosted web application that gives you a live view of every computer on your network from a single browser tab. A small agent installed on each machine reports its hardware metrics every few seconds; the central server stores the data and serves a responsive dashboard where you can inspect, compare, and export the health of your entire fleet.

---

## Features

| Category | Details |
|---|---|
| **Live monitoring** | CPU, RAM, disk, network, uptime — updated in real time via polling |
| **Fleet view** | Online/offline status for all registered machines at a glance |
| **Network map** | Visual layout of devices by network location |
| **Alerts** | Configurable thresholds that trigger visual alerts when metrics exceed limits |
| **Reports** | Export historical data per device as **PDF** or **Excel** |
| **Authentication** | Login-protected dashboard with session management |
| **Themes & i18n** | Light, dark, and blue themes; English and Spanish interface |
| **Agent distribution** | Pre-built `agent.exe` for Windows endpoints — no Python required on clients |

---

## Architecture

```
┌─────────────────────────────────────┐
│            SysPulse Server          │
│  FastAPI + SQLAlchemy + SQLite      │
│  ┌───────────────────────────────┐  │
│  │  REST API  /api/...           │  │
│  │  Static SPA  /  (app.html)    │  │
│  └───────────────────────────────┘  │
└────────────────┬────────────────────┘
                 │  HTTP
      ┌──────────┴──────────┐
      │                     │
┌─────┴──────┐        ┌─────┴──────┐
│  PC Agent  │  ...   │  PC Agent  │
│  (Python / │        │  (.exe)    │
│   .exe)    │        │            │
└────────────┘        └────────────┘
```

- **`pc-monitor/`** — FastAPI server + single-page frontend (`app.html`). Run this on any machine reachable by the agents.
- **`pc-agent/`** — Lightweight Python agent (also ships as a standalone Windows `.exe`). Install on every computer you want to monitor.

---

## Quick Start

### 1 — Clone the repository

```bash
git clone https://github.com/SysPulseweb/SysPulse.git
cd SysPulse
```

### 2 — Start the monitoring server

```bash
cd pc-monitor
pip install -r requirements.txt   # fastapi, uvicorn, sqlalchemy, reportlab, openpyxl, matplotlib
python server.py
```

Open `http://127.0.0.1:8000` in your browser. Default credentials are created on first run.

### 3 — Deploy an agent on each PC

**Option A — Run from source (requires Python)**

```bash
cd pc-agent
pip install requests psutil
python agent.py
```

**Option B — Use the pre-built executable (Windows, no Python needed)**

Copy `pc-agent/PACKAGE/` to the target machine and run `agent.exe`. Edit `config.json` to set the server URL before starting.

```json
{
  "server_url": "http://<your-server-ip>:8000",
  "interval": 5
}
```

---

## Configuration

### Server (`pc-monitor/`)

| File | Purpose |
|---|---|
| `server.py` | Main application — edit host/port at the bottom of the file |
| `monitor.db` | SQLite database (auto-created on first run) |
| `run_server.bat` | Windows convenience launcher |

### Agent (`pc-agent/PACKAGE/config.json`)

| Key | Default | Description |
|---|---|---|
| `server_url` | `http://127.0.0.1:8000` | URL of the SysPulse server |
| `interval` | `5` | Reporting interval in seconds |

---

## Tech Stack

- **Backend:** Python 3.10+, FastAPI, SQLAlchemy, SQLite
- **Frontend:** Vanilla JavaScript, HTML5, CSS3 (single-file SPA, no build step)
- **Reports:** ReportLab (PDF), openpyxl (Excel), Matplotlib (charts)
- **Agent packaging:** PyInstaller

---

## Project Structure

```
SysPulse/
├── pc-monitor/
│   ├── server.py          # FastAPI application
│   ├── run_server.bat     # Windows launcher
│   └── static/
│       └── app.html       # Single-page frontend (HTML + CSS + JS)
└── pc-agent/
    ├── agent.py           # Agent source
    ├── agent.spec         # PyInstaller spec
    ├── run_agent.bat      # Windows launcher
    └── PACKAGE/           # Distributable bundle (agent.exe + config.json)
```

---

## Authors

**Jesús David Arbelaez Castro** — jesus.arbelaez00@usc.edu.co  
**Joan Sebastián Aguirre Drombo** — joan.aguirre00@usc.edu.co

*Systems Engineering students — Universidad Santiago de Cali*

---

## License

This project is licensed under the [MIT License](LICENSE).
