# Module 16 — Electrochemistry

**File:** `modules/chemistry-calculator/electrochemistry.py`

*On the web page, **Cell from two half-cells** lets you pick both half-cells from the data-booklet table: it decides which is the cathode, writes both half-equations and the balanced overall equation, and works out n, E°cell and ΔG°.*
**Entry point:** `electrochemistry_menu()`
**Dependencies:** `constants.py` (F, R, REDUCTION_POTENTIALS)

---

## Overview

The Electrochemistry module covers the quantitative side of redox chemistry: cell potentials, the thermodynamic link between ΔG° and E°, Faraday's law for electrolysis mass calculations, the Nernst equation for non-standard conditions, and tools to identify spontaneity and cell type. It uses a built-in table of 21 standard reduction potentials drawn from `constants.py`.

---

## Sub-Calculators

### 1 — Standard Cell Potential (E°cell)

Calculates the standard cell potential from two half-cell reduction potentials:

**E°cell = E°cathode − E°anode**

You enter the oxidised/reduced pair for each half-cell (e.g. `Cu2+/Cu`, `Zn2+/Zn`) and the calculator looks them up in the built-in table. Reduction always happens at the cathode (higher E°); oxidation at the anode (lower E°).

#### Built-in reduction potential table (V vs SHE)

| Half-cell | E° (V) |
|-----------|--------|
| F₂/F⁻ | +2.87 |
| MnO₄⁻/Mn²⁺ | +1.51 |
| Cl₂/Cl⁻ | +1.36 |
| Cr₂O₇²⁻/Cr³⁺ | +1.33 |
| Br₂/Br⁻ | +1.07 |
| Ag⁺/Ag | +0.80 |
| Fe³⁺/Fe²⁺ | +0.77 |
| I₂/I⁻ | +0.54 |
| Cu²⁺/Cu | +0.34 |
| H⁺/H₂ | 0.00 |
| Pb²⁺/Pb | −0.13 |
| Ni²⁺/Ni | −0.26 |
| Fe²⁺/Fe | −0.44 |
| Zn²⁺/Zn | −0.76 |
| Al³⁺/Al | −1.66 |
| Mg²⁺/Mg | −2.37 |
| Na⁺/Na | −2.71 |
| Ca²⁺/Ca | −2.87 |
| K⁺/K | −2.92 |
| Li⁺/Li | −3.04 |

*(Full 21-entry table stored in `constants.py`)*

---

### 2 — Gibbs Energy from Cell Potential

Calculates the standard Gibbs energy change from the standard cell potential:

**ΔG° = −nFE°**

| Variable | Meaning |
|----------|---------|
| `n` | Moles of electrons transferred |
| `F` | Faraday constant = 96 485 C/mol |
| `E°` | Standard cell potential (V) |
| `ΔG°` | Standard Gibbs energy change (J, displayed in kJ) |

You can also work backwards: enter ΔG° and n to find E°.

---

### 3 — Faraday's Law (Electrolysis)

Calculates the mass of substance deposited or consumed during electrolysis:

**m = (I × t × M) / (n × F)**

| Variable | Meaning |
|----------|---------|
| `m` | Mass deposited (g) |
| `I` | Current (A) |
| `t` | Time (s) |
| `M` | Molar mass of the substance (g/mol) |
| `n` | Moles of electrons per mole of substance |
| `F` | Faraday constant = 96 485 C/mol |

Solve for any one variable — leave it blank and provide the other four.

---

### 4 — Nernst Equation (HL)

Calculates the cell potential under non-standard conditions:

**E = E° − (RT / nF) × ln Q**

| Variable | Meaning |
|----------|---------|
| `E` | Cell potential under non-standard conditions (V) |
| `E°` | Standard cell potential (V) |
| `R` | Gas constant = 8.314 J/mol·K |
| `T` | Temperature (K) |
| `n` | Moles of electrons transferred |
| `F` | Faraday constant = 96 485 C/mol |
| `Q` | Reaction quotient |

Enter E°, T, n, and Q to find E. At 25 °C the equation simplifies to `E = E° − (0.0257/n) ln Q`.

---

### 5 — Spontaneity Checker

Determines whether a redox reaction is spontaneous under standard conditions:

| Condition | Spontaneous? |
|-----------|-------------|
| E°cell > 0 | Yes — galvanic cell |
| E°cell < 0 | No — electrolytic (requires external power) |
| E°cell = 0 | At equilibrium |

Also shows the corresponding ΔG° sign for confirmation.

---

### 6 — Galvanic vs Electrolytic Identifier

Given a cell setup (or just the E°cell value), classifies the cell:

- **Galvanic (voltaic) cell** — spontaneous reaction, converts chemical energy to electrical energy (E°cell > 0)
- **Electrolytic cell** — non-spontaneous reaction, requires electrical energy input (E°cell < 0)

---

## Notes

- All reduction potentials are at **25 °C and 1 M / 1 atm** (standard conditions).
- The Nernst equation uses **natural log (ln)**, not log₁₀.
- `F = 96 485 C/mol` and `R = 8.314 J/mol·K` are imported from `constants.py`.

---

## See Also

- [[Module-Thermodynamics]] — ΔG = ΔH − TΔS connects to ΔG° = −nFE°
- [[Module-ICE-Solver]] — Q and K appear in the Nernst equation as well
- [[Diagnostics]] — `test_files/run_diagnostics.py` covers electrochemistry test cases
