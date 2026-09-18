# Module 14 — Thermodynamics

**File:** `modules/chemistry-calculator/thermodynamics.py`
**Entry point:** `thermodynamics_menu()`

---

## Overview

The Thermodynamics module covers the core energy calculations in IB Chemistry: calorimetry, Hess's Law, bond enthalpy, standard enthalpy of reaction, and Gibbs free energy. It is the largest module and includes a built-in table of IB-standard bond enthalpies and specific heat capacities so you don't have to look them up.

---

## Sub-Calculators

### 1 — Calorimetry (q = mcΔT)

Calculates heat transfer using the equation **q = m × c × ΔT**, where:

| Variable | Meaning |
|----------|---------|
| `q` | Heat transferred (J or kJ) |
| `m` | Mass of solution/substance (g) |
| `c` | Specific heat capacity (J/g·K) |
| `ΔT` | Temperature change (°C or K) |

You can solve for **any one of the four variables** — leave the unknown blank and provide the other three. A table of built-in specific heat capacities is shown for convenience (water = 4.18 J/g·K by default).

---

### 2 — Hess's Law

Combines a series of thermochemical equations (with their ΔH values) to find the ΔH of a target reaction. Enter each step equation and its ΔH; the calculator checks the algebra and sums the values.

---

### 3 — Bond Enthalpy

Estimates the enthalpy of reaction from bond breaking and forming:

**ΔH = Σ(bonds broken) − Σ(bonds formed)**

The calculator includes a built-in table of **34 common bond types** (H–H, C–H, O=O, N≡N, C=O, etc.) based on IB data booklet values. You list the bonds broken in the reactants and the bonds formed in the products; the calculator looks up each value and computes the total.

#### Built-in bond table (kJ/mol)

| Bond | kJ/mol | Bond | kJ/mol |
|------|--------|------|--------|
| H–H | 436 | C–H | 414 |
| O=O | 498 | C–O | 358 |
| O–H | 463 | C=O | 804 |
| N≡N | 945 | C–C | 346 |
| N–H | 391 | C=C | 614 |
| Cl–Cl | 242 | C≡C | 839 |
| H–Cl | 431 | N–O | 201 |
| H–F | 562 | N=O | 587 |

*(The table used by the calculator is `BOND_ENTHALPIES` in `thermodynamics.py`; values match the IB data booklet, e.g. CH₄ combustion gives the standard −808 kJ. Lookups work in either order and any case: `H-O`, `o-h`, `cl-cl`.)*

---

### 4 — Standard Enthalpy of Reaction (ΔH°rxn)

Calculates **ΔH°rxn = Σ ΔH°f (products) − Σ ΔH°f (reactants)** using standard enthalpies of formation. You enter each species, its stoichiometric coefficient, and its ΔH°f value (kJ/mol).

---

### 5 — Gibbs Free Energy (ΔG = ΔH − TΔS)

Solves for any of the three variables given the other two:

| Variable | Meaning |
|----------|---------|
| `ΔG` | Gibbs free energy change (kJ/mol) |
| `ΔH` | Enthalpy change (kJ/mol) |
| `T` | Temperature (K) |
| `ΔS` | Entropy change (J/mol·K) — divided by 1000 internally |

Also gives a **qualitative spontaneity analysis** (below).

**ΔG° and K (HL):** `gibbs_from_K(K, T)` uses ΔG° = −RT ln K, and `K_from_gibbs(ΔG°, T)` goes the other way (e.g. K = 1.00 × 10³ at 298 K → ΔG° = −17.1 kJ mol⁻¹).

**Web UI:** enter ΔS in **J K⁻¹ mol⁻¹** as given in IB questions (e.g. −199); the working shows the ÷ 1000 step. The Thermodynamics module also offers **ΔH°rxn from ΔH°f values**, **ΔG° ↔ K** and **spontaneity from the signs of ΔH and ΔS** (with the crossover temperature).

Qualitative spontaneity analysis:

| ΔH | ΔS | Spontaneity |
|----|----|-------------|
| − | + | Always spontaneous |
| + | − | Never spontaneous |
| − | − | Spontaneous at low T |
| + | + | Spontaneous at high T |

---

## Notes

- Bond enthalpy calculations give **estimates** only — they use average bond energies, not exact values for a specific molecule.
- ΔG uses T in **Kelvin** and ΔS in **J/mol·K** (the calculator converts automatically).
- **ΔS°rxn** = Σ n·S°(products) − Σ n·S°(reactants), in J K⁻¹ mol⁻¹ (S° is positive even for elements).
- R comes from `constants.py`; bond enthalpies and specific heats are tables in `thermodynamics.py`.

---

## See Also

- [[Module-ICE-Solver]] — Equilibrium and Gibbs energy is closely related to Kc/Kp
- [[Module-Electrochemistry]] — ΔG° = −nFE° connects thermodynamics and electrochemistry
- [[Diagnostics]] — `test_files/test_thermodynamics.py` has automated tests for this module
