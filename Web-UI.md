# Web UI

**Files:** `ui_interface/app.py` (Flask API), `ui_interface/index.html`,
`ui_interface/static/style.css`, `ui_interface/static/app.js`, `ui_interface/static/fonts/`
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

### Working with answers (September 2026)

| Control | What it does |
|---------|--------------|
| **Answers: Auto / 2–6 s.f.** | Rounds every numeric answer to the chosen number of significant figures. Auto shows 4 s.f. In Detail mode the full working stays and a final line is added: *"Answer to 3 s.f.: P = 99.2 kPa"*. Formulas and equations are never rounded. |
| **≡ Detail / ◼ Compact** | Full working, or just the answer. Switching re-renders the answer already on screen. |
| **⧉ Copy** | Copies what is on the screen (answer, working, warnings). |
| **★ Try example** | Fills the form with a worked IB-style example — one for every module and every option (56 in total). |
| **⟲ Recent** | The last 20 answers, kept in your browser. Click one to see it again; Clear empties the list. |
| **Enter** | Calculates, from any field. |
| **→ % Yield** | After a limiting-reactant calculation in grams, sends the theoretical yield of a chosen product straight into the % Yield module. |

Preferences (theme, accent, detail mode, significant figures) and the recent list are stored in that browser only — nothing is sent anywhere.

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
| `POST /api/gas_laws` | [[Module-Gas-Laws]] |
| `POST /api/acid_base` | [[Module-Acid-Base]] |
| `POST /api/thermo` | [[Module-Thermodynamics]] |
| `POST /api/ice` | [[Module-ICE-Solver]] |
| `POST /api/electrochem` | [[Module-Electrochemistry]] |
| `POST /api/kinetics` | [[Module-Kinetics]] |

---

### Modules and options

Every module option is reachable from the page, including the tools added in September 2026:

| Module | Options |
|--------|---------|
| Mole Conversions | mass ↔ moles ↔ particles ↔ volume; the molar-mass box also accepts a **formula** (`CaCO3`) |
| Equation Balancer | molecular and **ionic** equations, half-equations, **acidic / basic** solution |
| Limiting Reactant | amounts in **mol or g**, blank coefficients = auto-balance, chain to % Yield |
| Gas Laws | ideal, combined, mixing, Graham, Dalton — in **kPa/Pa/bar/mmHg, dm³/cm³/m³, K/°C** |
| Acid-Base | pH converter, strong/weak acid and base, buffer, titration, **salt pH**, **pKa from half-equivalence**, identifier |
| Thermodynamics | calorimetry, Hess, bond enthalpy, ΔH° from ΔH°f, **ΔS° from S°**, ΔG = ΔH − TΔS, ΔG° ↔ K, spontaneity from signs |
| Equilibrium | ICE table, **Q vs K**, **Le Chatelier**, **Kc ↔ Kp** |
| Electrochemistry | **cell from two half-cells (table)**, manual E° values, Faraday, Nernst |
| Kinetics | order from experiments, Arrhenius, half-life, integrated rate laws, **Arrhenius graph (ln k vs 1/T)**, k units |
| Empirical Formula | masses or percentages, **combustion analysis**, **molecular formula from Mr** |
| Solutions | c = n/V, n = cV, V = n/c, from a mass, mass for a standard solution, g dm⁻³ ↔ mol dm⁻³, dilution, ppm |
| Isotopes | Ar from abundances, abundances from Ar |
| Uncertainty | absolute ↔ %, adding, multiplying, powers, % error, significant figures |
| Electron Configuration | full and noble-gas shorthand, atoms and ions |
| IHD | rings and π bonds from a molecular formula |

### Request details added in September 2026

| Endpoint | New fields |
|----------|-----------|
| `/api/gas_laws` | `p_unit` (atm, kPa, Pa, bar, mmHg), `v_unit` (L, dm3, mL, cm3, m3), `t_unit` (K, C) — default atm / L / K; response `unit` + `unit_label` |
| `/api/equation` | `medium` ("", "acidic", "basic"); response `added`, `reactants`, `products`, and notes in `warnings` |
| `/api/limiting` | `unit` ("mol" or "g"), each reactant's `amount` (old `moles` still accepted), blank coefficients = auto-balance; response `limiting_all`, `yields_g`, `leftovers_g`, `equation`, `balanced` |
| `/api/thermo` (gibbs) | `dS` is now in **J/(mol·K)** |
| `/api/thermo` | new types `std_enthalpy`, `gibbs_k`, `spontaneity` |
| `/api/ice` | `type`: `table` (default), `q_vs_k`, `le_chatelier`, `kc_kp` |
| `/api/kinetics` | new type `integrated` (0/1/2 order) |
| `/api/acid_base` | new type `titration` (volumes in cm³, mole ratio, optional strengths) |
| `/api/electrochem` | new type `cell_pick` (two half-cell labels) |
| `GET /api/reduction_potentials` | the 21 standard reduction potentials, highest first |
| `POST /api/solutions` | concentration, moles, volume, from_mass, mass_needed, convert, dilution, ppm |
| `POST /api/isotopes` | ar, abundance |
| `POST /api/uncertainty` | convert, add, multiply, power, error, sigfig |
| `POST /api/electron_config` | element + charge |
| `POST /api/ihd` | molecular formula |
| `/api/empirical` | `type`: masses (default), combustion, molecular |
| `/api/thermo` | also `entropy` |
| `/api/kinetics` | also `arrhenius_graph` |
| `/api/acid_base` | also `salt`, `half_equivalence` |

Every successful response also carries **`answers`** — the numeric results as
`{label, value, unit}` in full precision, which is what the significant-figure
setting rounds. Text such as "Limiting reactant: O2" comes back as `headline`.

All formula fields accept lower case, and responses are strict JSON (infinite values are sent as `null`).

---

## Running the Web UI

```bash
cd modules/chemistry-calculator
pip install -r requirements.txt   # includes flask
python ui_interface/app.py
```

Then open **http://localhost:5000** in your browser.

### Settings

| Environment variable | Default | Meaning |
|----------------------|---------|---------|
| `CHEMCALC_DEBUG` | off | `1` turns on Flask's debugger — local use only, it allows running code on the server |
| `CHEMCALC_HOST` | `127.0.0.1` | Set to `0.0.0.0` to accept connections from other machines |
| `PORT` | `5000` | Port to listen on |

Only `ui_interface/static/` is served to the browser, so `app.py`, the server log
and the calculator modules cannot be downloaded. Responses carry
`Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy` and
`X-Frame-Options` headers.

---

## Notes

- Debug mode is **off** unless `CHEMCALC_DEBUG=1`, and the server listens on localhost only unless `CHEMCALC_HOST` says otherwise.
- All calculation errors are returned as `{"error": "..."}` with HTTP 400 and a readable message (e.g. *"A required number is blank."*, *"Missing value: n"*), so the front-end displays them cleanly rather than crashing.
- The **= Calculate** button lights up once every required field is filled. Fields with a "—" placeholder (the solve-for / optional ones) and fields with a default (T = 298.15) don't block it.
- The gas-law form has a *Units* row, the balancer a *Solution* dropdown, and the limiting-reactant form an *Amounts in* (mol / g) dropdown.
- `test_files/test_api.py` checks that every request the page sends matches what the server expects, and `test_files/test_ui.py` clicks through the real page in a browser.
- The Flask app uses `sys.path` manipulation to import the sibling module files — run it from the `chemistry-calculator/` directory.

---

## See Also

- [[Project-History]] — the FX-11 → FX-17 redesign in context
- [[Diagnostics]] — the automated test suite for the backend logic
