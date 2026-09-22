# Chemistry Calculator — Wiki

Welcome to the wiki for the **IB Chemistry Calculator**, a personal project by Felipe "Pipe" Fonseca. It covers the quantitative topics in IB Chemistry — 22 modules — on a computer through a command-line interface and a browser-based web UI, and on a **Casio fx-CG50 graphing calculator** through two separate builds.

---

## Where it runs

| Version | What it is | Page |
|---|---|---|
| **Desktop** | Python CLI and Flask web UI — all 22 modules | [[Web-UI]] |
| **fx-CG50 add-in** | a native `.g3a` application with its own MENU icon, softkeys and colour | [[Casio-fx-CG50-Add-in]] |
| **fx-CG50 Python port** | ten `.py` files for the calculator's Python app — installs nothing | [[Casio-fx-CG50-Python-Port]] |

All three are tested against the same hand-worked IB answers, so they cannot
quietly disagree with one another.

---

## Modules

| # | Module | Wiki Page |
|---|--------|-----------|
| 1 | Mole Conversions | [[Module-Mole-Conversions]] |
| 2 | Empirical Formula Calculator | [[Module-Empirical-Formula]] |
| 3 | Equation Balancer | [[Module-Equation-Balancer]] |
| 4 | Limiting Reactant Calculator | [[Module-Limiting-Reactant]] |
| 5 | Percent Composition Calculator | [[Module-Percent-Composition]] |
| 6 | Volume ↔ Mass Conversions | [[Module-Volume-Mass-Conversions]] |
| 7 | Oxidation Number Calculator | [[Module-Oxidation-Numbers]] |
| 8 | Atom Economy Calculator | [[Module-Atom-Economy]] |
| 9 | Ionic Bonding Calculator | [[Module-Ionic-Bonding]] |
| 10 | Percentage Yield Calculator | [[Module-Percentage-Yield]] |
| 11 | Periodic Table | [[Module-Periodic-Table]] |
| 12 | Gas Laws Calculator | [[Module-Gas-Laws]] |
| 13 | Acid-Base Chemistry Calculator | [[Module-Acid-Base]] |
| 14 | Thermodynamics | [[Module-Thermodynamics]] |
| 15 | Equilibrium & ICE Table Solver | [[Module-ICE-Solver]] |
| 16 | Electrochemistry | [[Module-Electrochemistry]] |
| 17 | Kinetics | [[Module-Kinetics]] |
| 18 | Solutions (concentration & dilution) | [[Module-Solutions]] |
| 19 | Isotopes & Relative Atomic Mass | [[Module-Isotopes]] |
| 20 | Uncertainties & Significant Figures | [[Module-Uncertainties]] |
| 21 | Electron Configuration | [[Module-Electron-Configuration]] |
| 22 | Index of Hydrogen Deficiency | [[Module-IHD]] |

---

## Other Pages

- [[Project-History]] — How and why this project started, and where it's going
- [[Web-UI]] — The Flask-based browser interface
- [[Casio-fx-CG50-Add-in]] — The native calculator application (`ChemCalc.g3a`)
- [[Casio-fx-CG50-Python-Port]] — The version for the calculator's Python app
- [[Diagnostics]] — The automated test suites (IB worked problems, API contract, 36 000-check stress test)

---

## Quick Start

```bash
git clone https://github.com/kubinokitsune/chem-calculator.git
cd chem-calculator/modules/chemistry-calculator
pip install -r requirements.txt

# CLI
python main.py

# Web UI
python ui_interface/app.py
# then open http://localhost:5000

# Run the tests
python test_files/run_diagnostics.py
python test_files/test_ib_chemistry.py
python test_files/stress_new_features.py
```

---

## Recent Changes (September 2026)

- **Gas laws in IB units** — kPa / Pa / bar / mmHg, dm³ / cm³ / m³, K / °C ([[Module-Gas-Laws]])
- **Ionic equations and half-equations**, with acidic/basic solution and the half-equation method for tricky redox ([[Module-Equation-Balancer]])
- **Limiting reactant in grams**, auto-balancing, and checks that catch wrong coefficients ([[Module-Limiting-Reactant]])
- ΔG° = −RT ln K, IB bond enthalpies, ΔS in J K⁻¹ mol⁻¹ on the web page, many input fixes — see [[Project-History]]
- **Every module option is now on the web page** — titration, ΔH°f, ΔG° ↔ K, Q vs K, Le Chatelier, Kc ↔ Kp, integrated rate laws, half-cell picker ([[Web-UI]])
- **Easier to use:** significant-figure setting, copy button, Enter to calculate, worked examples, recent calculations ([[Web-UI]])
- **Tested and tidied:** browser click-through tests, GitHub Actions on every push, page split into `static/style.css` + `static/app.js`, safer hosting defaults ([[Diagnostics]])
- **Five new IB topics** — solutions and dilution, isotopes and Ar, uncertainties, electron configuration, IHD — plus molecular formula, combustion analysis, ΔS° from S° values, the Arrhenius graph method, salt pH and pKa from half-equivalence
