# Web UI

**Files:** `modules/chemistry-calculator/ui_interface/app.py`, `ui_interface/index.html`  
**Framework:** Flask (Python)

---

## Overview

The web UI is a browser-based interface that exposes all 11 calculator modules through a single-page application. It was built in **late 2025** as the project grew beyond what a command-line menu could comfortably handle.

The design principle was to **reuse the existing Python modules without modifying them**. The Flask app (`app.py`) sits in front of the calculation logic and translates HTTP requests into function calls.

---

## Architecture

```
Browser  ──HTTP POST──▶  Flask (app.py)  ──import──▶  Python modules
         ◀──JSON──────
```

- The front-end (`index.html`) sends JSON to the API
- Flask routes the request to the correct module function
- The result comes back as JSON and is rendered in the browser
- No page reloads — everything happens via `fetch()`

---

## API Endpoints

| Endpoint | Module |
|----------|--------|
| `POST /api/mole` | [[Module-Mole-Conversions]] |
| `POST /api/empirical` | [[Module-Empirical-Formula]] |
| `POST /api/equation` | [[Module-Equation-Balancer]] |
| `POST /api/limiting` | [[Module-Limiting-Reactant]] |
| `POST /api/percent` | [[Module-Percent-Composition]] |
| `POST /api/volume` | [[Module-Volume-Mass-Conversions]] |
| `POST /api/oxidation` | [[Module-Oxidation-Numbers]] |
| `POST /api/atom_eco` | [[Module-Atom-Economy]] |
| `POST /api/ionic` | [[Module-Ionic-Bonding]] |
| `POST /api/yield_calc` | [[Module-Percentage-Yield]] |
| `POST /api/periodic` | [[Module-Periodic-Table]] |

---

## Running the Web UI

```bash
cd modules/chemistry-calculator
pip install -r requirements.txt   # includes flask
python ui_interface/app.py
```

Then open **http://localhost:5000** in your browser.

---

## Notes

- The server runs in debug mode on port 5000 by default — do not expose this to the internet as-is.
- All calculation errors from the Python modules are caught and returned as JSON `{"error": "..."}`, so the front-end can display them cleanly rather than crashing.
- The Flask app uses `sys.path` manipulation to import the sibling module files — this is why it must be run from the `chemistry-calculator/` directory.
