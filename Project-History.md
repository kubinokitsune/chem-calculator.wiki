# Project History

## The Beginning — May 2025

The project started in **May 2025** out of a practical problem: while working on IB Chemistry coursework, there were a lot of small but tedious calculations — mole conversions, empirical formulas, percent compositions — that took time to do by hand and were easy to mess up.

The idea was simple: instead of just looking up how to do the calculations, build a tool that does them. Learning by building.

The first modules written were the most fundamental ones — **mole conversions** and **empirical formula** — because those came up the most often. Each module was written as a standalone Python script with a simple text menu, which made it easy to test and run without needing anything else installed.

---

## Growing the Module Set — Mid 2025

Over the following months, modules were added one by one as new topics came up in class or in practice problems:

- **Equation Balancer** — using `sympy`'s linear algebra to solve balancing as a null-space problem, rather than doing it by trial and error
- **Limiting Reactant** — finds which reactant runs out first and calculates theoretical yield and leftover amounts
- **Percent Composition** — full formula parser that handles nested parentheses, brackets, and hydrates (e.g. `CuSO4·5H2O`)
- **Oxidation Numbers** — rule-based solver that applies IB oxidation rules in priority order and algebraically solves for the one unknown element
- **Atom Economy** — a green chemistry metric that measures how much of the reactant mass ends up in the desired product
- **Ionic Bonding** — classifies bonds based on electronegativity difference and writes ionic formulas
- **Percentage Yield** — solves for any of the three yield values given the other two

Each module was built as a self-contained `.py` file that could be called from the main menu, making it easy to add new ones without touching anything that already worked.

---

## The Main Menu — `main.py`

As the number of modules grew, a central `main.py` was written to tie everything together. Each module is **lazy-loaded** — it only gets imported when selected from the menu. This keeps startup fast and means a broken or missing module doesn't crash the whole program.

---

## The Web UI — Late 2025

In late 2025, work began on a **real user interface**. The goal was to move away from the command line and make the calculator accessible in a browser, without having to rewrite any of the calculation logic.

The solution was a **Flask backend** (`ui_interface/app.py`) that exposes each module as a REST API endpoint, paired with a single `index.html` front-end. All 11 modules available at the time were wired up through the web interface.

There is also an early-stage **C-based UI** (`modules/user interface/`) being developed in parallel as a lower-level interface experiment.

---

## New Modules — 2026

Two major new modules were added, expanding the calculator from 11 to 13 topics:

- **[[Module-Gas-Laws]]** — covers the ideal gas law (PV = nRT), combined gas law, molar volume, Graham's law of effusion, and Dalton's law of partial pressures. Solves for any unknown variable given the others.

- **[[Module-Acid-Base]]** — the most complex module to date. Covers pH/pOH/[H⁺]/[OH⁻] interconversion, strong and weak acid/base pH calculation (with quadratic fallback when the 5% approximation fails), Ka/Kb/pKa/pKb conversions, buffer pH using Henderson-Hasselbalch, an acid/base identifier, and a titration calculator.

Alongside these, a rigorous **[[Diagnostics|automated diagnostic suite]]** (`run_diagnostics.py`) was written. It tests every function across all modules — over 90 individual test cases — with no user input required.

---

## Expanding to 17 Modules — 2026

Four advanced modules were added, taking the calculator from 13 to **17 topics** and covering the full depth of IB Chemistry SL/HL:

- **[[Module-Thermodynamics]]** — calorimetry (q = mcΔT, solve any variable), Hess's Law, bond enthalpy (with a built-in IB table of 34 bond types), standard enthalpy of reaction from formation enthalpies, and Gibbs free energy (ΔG = ΔH − TΔS) with qualitative spontaneity analysis.

- **[[Module-ICE-Solver]]** — an ICE (Initial-Change-Equilibrium) table builder that uses a bisection method to solve for x when the quadratic approximation is insufficient, plus a Kc ↔ Kp converter, a Q vs K comparison tool, and a Le Chatelier's principle predictor covering all four disturbance types (concentration, pressure, temperature, catalyst).

- **[[Module-Electrochemistry]]** — standard cell potential (E°cell = E°cathode − E°anode), Gibbs energy from cell potential (ΔG° = −nFE°), Faraday's law electrolysis calculations (mass, current, time), the Nernst equation for non-standard conditions, and a spontaneity/cell-type checker. Draws on a built-in table of 21 standard reduction potentials.

- **[[Module-Kinetics]]** — rate law determination from initial rates (log method), the Arrhenius equation (solve for Ea or k₂), first-order half-life (t½ = ln 2 / k), integrated rate laws for 0th, 1st, and 2nd order reactions (solve for [A]t or t), and automatic rate constant units from reaction order.

A shared **`constants.py`** module was also introduced to centralise physical constants (R, F, Avogadro, etc.), reduction potentials, and bond enthalpies so every module reads from the same source.

---

## Accuracy Pass, IB Testing & New Features — September 2026

A full review of the calculation code, then testing against IB-style problems and the web front end.

**Bugs fixed**
- Lower-case formulas were misread (`nh3` → nihonium, `hno3` → nobelium, `co2` → cobalt)
- The balancer couldn't handle brackets (`Ca(OH)2`) and got hydrates wrong; it now refuses equations that are really two reactions instead of returning a zero coefficient
- ICE solver: reactions starting from products returned 0, and very small K crashed
- Metal hydrides (NaH, LiAlH₄), ionic formulas with brackets (Al₂(SO₄)₃), CH₃COOH identified as a base, empirical formulas from noisy data, 22.4 vs 22.7 dm³ mismatch between modules
- Bond enthalpies aligned with the IB data booklet (CH₄ combustion = −808 kJ)
- Web page: ΔS unit (kJ vs J), lower-case input, `→` arrows, `Infinity` in JSON, and a Calculate button that could never enable on "solve-for" forms

**New**
- Gas laws in kPa / Pa / m³ / dm³ / cm³ / °C ([[Module-Gas-Laws]])
- Ionic equations, half-equations, acidic/basic solutions and the half-equation method for redox ([[Module-Equation-Balancer]])
- Limiting reactant in grams with auto-balancing and wrong-coefficient detection ([[Module-Limiting-Reactant]])
- ΔG° = −RT ln K ([[Module-Thermodynamics]])
- New test suites: IB worked problems, API contract tests and a 36 000-check stress test ([[Diagnostics]])

---

## Finishing the Web UI — September 2026

Three batches of work on the browser interface.

**1 — Everything the modules can do is now on the page.** Titration; ΔH°rxn from
ΔH°f; ΔG° ↔ K; spontaneity from the signs of ΔH and ΔS; Q vs K, Le Chatelier and
Kc ↔ Kp; integrated rate laws; a half-cell picker that writes the overall redox
equation; and a molar-mass box that accepts a formula.

**2 — Easier to use.** A significant-figure setting (Auto, 2–6 s.f.) that rounds
answers without touching formulas, a copy button, Enter to calculate, a worked
example for every module and option, a list of recent calculations, and a link
from Limiting Reactant into % Yield. Along the way, several modules that had been
ignoring the Detail/Compact setting were put through one shared display.

**3 — Engineering.** `index.html` was split into `static/style.css` and
`static/app.js`; only that folder is served, so `app.py` and the server log can no
longer be downloaded; Flask debug mode became opt-in (`CHEMCALC_DEBUG=1`) and the
server listens on localhost by default; security headers were added; and
[GitHub Actions](https://github.com/kubinokitsune/chem-calculator/actions) now runs
all eight suites on every push, including a **browser click-through test** that
drives the real page in Chromium.

---

## Filling the IB Gaps — September 2026

A review against the IB syllabus found topics the calculator could not do, so
five modules were added — **solutions and dilution** (c = n/V, c₁V₁ = c₂V₂,
standard solutions, ppm), **isotopes and relative atomic mass** (including
working backwards from Ar), **uncertainties and significant figures** for IA
work, **electron configuration** (with the Cr/Cu exceptions and 4s-before-3d for
ions) and the **index of hydrogen deficiency** — taking the calculator from 17 to
**22 modules**.

Existing modules gained the pieces they were missing: molecular formula from the
empirical formula and Mr, combustion analysis, ΔS° from standard entropies, the
graphical Arrhenius method, the pH of salt solutions, and pKa from the
half-equivalence point.

---

## Current State — September 2026

| Layer | Status |
|-------|--------|
| 22 calculation modules | Complete |
| CLI (`main.py`) | Complete — options 1–22 |
| Flask web UI (CHEMCALC FX-17) | All 22 modules connected and contract-tested |
| [[Casio-fx-CG50-Python-Port]] | Complete — ten files for the calculator's Python app |
| [[Casio-fx-CG50-Add-in]] | Complete — `ChemCalc.g3a`, running on real hardware |
| Test suites | 11 suites, ~37 700 automated checks, run in CI on every push |
| C UI | Superseded by the fx-CG50 add-in |

---

## Onto the calculator — September 2026

The handheld idea turned into two builds rather than one.

The **Python port** came first: the same chemistry rewritten for MicroPython
1.9.4 with no f-strings, no classes and an ASCII console, split into ten files
so the app loads one topic at a time and stays inside the calculator's RAM.

Then the obvious question — could it look like Statistics or Financial rather
than a console program? It could not, in Python: the fx-CG50's Python app has
**no way to read a keypress at all**, so softkeys and arrow-key menus are
impossible from a `.py` file. That meant a **native add-in in C**, built with
the fxSDK and gint, and it meant the chemistry had to be written a third time.

It was written to stay testable: the core is plain C99 that includes no
calculator headers, so the same files compile for the add-in and for tests on a
PC, and a fake screen and keypad let the tests drive the real menus and entry
fields. 349 checks cover it.

Three bugs only the real calculator could show: the add-in would not start at
all until it was given an internal name, it would not start a *second* time
until `gint_setrestart(1)` was called, and number printing had to stop relying
on the calculator's C library, which is not the one the tests run against.

Next ideas: hosting the web version somewhere students can reach, and a TI-84
Plus CE version.
