# Web UI

**Files:** `modules/chemistry-calculator/ui_interface/app.py`, `ui_interface/index.html`
**Framework:** Flask (Python)

---

## Overview

The web UI is a browser-based interface for the calculator. It exposes every module through a single-page application — no page reloads, no installation required beyond Python. The UI has gone through two major design generations, tracked by the version number in the title bar.

---

## Generation 1 — CHEMCALC FX-11

The first web UI launched in **late 2025** alongside the original 11 Python modules. Its goal was simple: take the CLI menus out of the terminal and make them clickable in a browser.

### Design

- **Title:** CHEMCALC FX-11
- **Layout:** flat grid of numbered buttons (01–11), one per module
- **Output:** a monospace green-on-black terminal-style display at the top
- **Theme:** dark mode by default, with a toggle to switch to a clean light mode
- **Module count:** 11

### Dark mode
The default view uses a dark slate background with a bright green phosphor-style output box — a deliberate nod to old scientific calculator displays.

### Light mode
The light theme uses soft blue-grey tones for the buttons and a pale green output area, keeping the same layout and font.

---

## Generation 2 — CHEMCALC FX-17

When the module count grew to 17, the UI was redesigned from the ground up. A flat grid of 17 buttons would be hard to navigate, so the modules are now **grouped by IB Chemistry topic**.

### Design

- **Title:** CHEMCALC FX-17 (version number matches the module count)
- **Layout:** labelled topic sections, each containing its modules as buttons
- **Input panel:** when you click a module, a dedicated input form slides in below the module list — no separate page needed
- **Output:** shows the formula used, the values substituted in, and the result on separate lines
- **Colour indicators:** five coloured dots in the header (blue, teal, purple, orange, red) map to topic categories at a glance
- **Detail mode:** a "Detail" button in the header expands the output to show additional working steps
- **Theme:** dark by default, light mode toggle in the top right

### Topic sections

| Section label | Modules |
|---------------|---------|
| STOICHIOMETRY | Mole Conv., Empirical Formula, Lim. Reactant, % Comp., Atom Economy, % Yield |
| STRUCTURE & BONDING | Oxidation #, Ionic Bond, Periodic Table |
| ENERGETICS | Thermodynamics |
| KINETICS | Kinetics |
| EQUILIBRIUM | ICE Solver |
| ACIDS & BASES | Acid-Base |
| ELECTROCHEMISTRY | Electrochemistry |
| TOOLS | Eqn Balancer, Vol/Mass, Gas Laws |

### Example — Mole Conversions selected

When "Mole Conv." is clicked, the active button highlights and the input panel appears:

```
OUTPUT
Formula:  n = mass / M
Values:   n = 245.0 g / 34.0 g·mol⁻¹
Result:   n = 7.20588 mol

──────────────────────────
MOLE CONVERSIONS
Conversion   [Mass → Moles ▾]
Mass (g)     [245          ]
Molar mass   [34           ]
             [= CALCULATE  ]
```

The output box updates in place — formula first, then the substituted values, then the result — so it is easy to check the working.

---

## Architecture

```
Browser  ──HTTP POST──▶  Flask (app.py)  ──import──▶  Python modules
         ◀──JSON──────
```

- The front-end (`index.html`) sends JSON to the Flask API via `fetch()`
- Flask routes the request to the correct Python module function
- The result is returned as JSON and rendered in the output box
- No page reloads at any point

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
| `POST /api/gaslaws` | [[Module-Gas-Laws]] |
| `POST /api/acidbase` | [[Module-Acid-Base]] |
| `POST /api/thermo` | [[Module-Thermodynamics]] |
| `POST /api/ice` | [[Module-ICE-Solver]] |
| `POST /api/electrochem` | [[Module-Electrochemistry]] |
| `POST /api/kinetics` | [[Module-Kinetics]] |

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
- All calculation errors from the Python modules are caught and returned as `{"error": "..."}` JSON, so the front-end displays them cleanly rather than crashing.
- The Flask app uses `sys.path` manipulation to import the sibling module files — run it from the `chemistry-calculator/` directory.

---

## See Also

- [[Project-History]] — the FX-11 → FX-17 redesign in context
- [[Diagnostics]] — the automated test suite for the backend logic
