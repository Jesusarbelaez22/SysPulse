<p align="center">
  <img src="pc-monitor/static/Logotipo.png" width="420" alt="SysPulse Logo">
</p>

<h1 align="center">SysPulse</h1>

<p align="center">
  <strong>Plataforma web de monitoreo en tiempo real para equipos en red</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-embebido-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img src="https://img.shields.io/badge/Frontend-Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Licencia-MIT-green?style=flat-square">
</p>

---

## ¿Qué es SysPulse?

SysPulse es una aplicación web autoalojada que permite monitorear en tiempo real todos los computadores conectados a una red, desde una sola interfaz en el navegador. Cada equipo ejecuta un agente ligero que reporta sus métricas de hardware cada pocos segundos; el servidor central almacena esa información y la presenta en un panel de control desde donde se puede inspeccionar, comparar y exportar el estado de toda la red.

---

## Funcionalidades

| Módulo | Descripción |
|---|---|
| **Monitoreo en vivo** | CPU, RAM, disco, red y tiempo de actividad, actualizados en tiempo real |
| **Vista de flota** | Estado en línea/fuera de línea de todos los equipos registrados de un vistazo |
| **Mapa de red** | Visualización de dispositivos según su ubicación en la red |
| **Alertas** | Umbrales configurables que disparan alertas visuales cuando una métrica los supera |
| **Reportes** | Exportación del historial por equipo en formato **PDF** o **Excel** |
| **Autenticación** | Panel protegido con inicio de sesión y gestión de sesiones |
| **Temas e idioma** | Temas claro, oscuro y azul; interfaz en español e inglés |
| **Distribución del agente** | `agent.exe` listo para Windows — no requiere Python en los clientes |

---

## Arquitectura

```
┌─────────────────────────────────────┐
│          Servidor SysPulse          │
│  FastAPI + SQLAlchemy + SQLite      │
│  ┌───────────────────────────────┐  │
│  │  API REST  /api/...           │  │
│  │  SPA estática  /  (app.html)  │  │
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

- **`pc-monitor/`** — Servidor FastAPI + frontend de página única (`app.html`). Se ejecuta en cualquier máquina accesible por los agentes.
- **`pc-agent/`** — Agente Python ligero (también disponible como `.exe` para Windows). Se instala en cada equipo que se quiera monitorear.

---

## Instalación y uso

### 1 — Clonar el repositorio

```bash
git clone https://github.com/Jesusarbelaez22/SysPulse.git
cd SysPulse
```

### 2 — Iniciar el servidor de monitoreo

```bash
cd pc-monitor
pip install -r requirements.txt
python server.py
```

Abrir en el navegador: `http://127.0.0.1:8000`

### 3 — Instalar el agente en cada equipo

**Opción A — Desde el código fuente (requiere Python)**

```bash
cd pc-agent
pip install requests psutil
python agent.py
```

**Opción B — Ejecutable precompilado (Windows, sin Python)**

Copiar la carpeta `pc-agent/PACKAGE/` al equipo destino y ejecutar `agent.exe`. Antes de iniciarlo, editar `config.json` con la dirección del servidor:

```json
{
  "server_url": "http://<ip-del-servidor>:8000",
  "interval": 5
}
```

---

## Configuración

### Servidor (`pc-monitor/`)

| Archivo | Descripción |
|---|---|
| `server.py` | Aplicación principal — el host y puerto se configuran al final del archivo |
| `monitor.db` | Base de datos SQLite (se crea automáticamente al primer arranque) |
| `run_server.bat` | Acceso directo para iniciar el servidor en Windows |

### Agente (`pc-agent/PACKAGE/config.json`)

| Clave | Valor por defecto | Descripción |
|---|---|---|
| `server_url` | `http://127.0.0.1:8000` | URL del servidor SysPulse |
| `interval` | `5` | Intervalo de reporte en segundos |

---

## Tecnologías utilizadas

- **Backend:** Python 3.10+, FastAPI, SQLAlchemy, SQLite
- **Frontend:** JavaScript puro, HTML5, CSS3 (SPA en un solo archivo, sin paso de compilación)
- **Reportes:** ReportLab (PDF), openpyxl (Excel), Matplotlib (gráficas)
- **Empaquetado del agente:** PyInstaller

---

## Estructura del proyecto

```
SysPulse/
├── pc-monitor/
│   ├── server.py          # Aplicación FastAPI
│   ├── run_server.bat     # Lanzador para Windows
│   └── static/
│       └── app.html       # Frontend (HTML + CSS + JS en un solo archivo)
└── pc-agent/
    ├── agent.py           # Código fuente del agente
    ├── agent.spec         # Spec de PyInstaller
    ├── run_agent.bat      # Lanzador para Windows
    └── PACKAGE/           # Bundle distribuible (agent.exe + config.json)
```

---

## Autores

**Jesús David Arbelaez Castro** — jesus.arbelaez00@usc.edu.co
**Joan Sebastián Aguirre Drombo** — joan.aguirre00@usc.edu.co

*Estudiantes de Ingeniería en Sistemas — Universidad Santiago de Cali*

---

## Licencia

Este proyecto está bajo la [Licencia MIT](LICENSE).
