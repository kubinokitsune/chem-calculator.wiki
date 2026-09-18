# Module 17 — Kinetics

**File:** `modules/chemistry-calculator/kinetics.py`

*(All six tools — order from experiments, Arrhenius, half-life, integrated rate laws, the **Arrhenius graph method** and k units — are on the web page too.)*

**Arrhenius graph:** give several (T, k) pairs and it plots ln k against 1/T, fits a line of best fit, and reads off Ea from the gradient (−Ea/R) and A from the intercept (ln A), with r² for the fit.
**Entry point:** `kinetics_menu()`
**Dependencies:** `constants.py` (R = 8.314 J/mol·K)

---

## Overview

The Kinetics module covers the quantitative aspects of reaction rates in IB Chemistry: determining rate laws from experimental data, working with the Arrhenius equation, calculating half-lives, using integrated rate laws to find concentration or time, and deriving units for the rate constant.

---

## Sub-Calculators

### 1 — Rate Law from Initial Rates

Determines the order with respect to each reactant and the overall rate law by comparing initial rate experiments.

**Method:** Uses the log method to find each individual order:

**order = log(r₂/r₁) / log([A]₂/[A]₁)**

You enter two experiments at a time, varying one reactant while holding others constant. The calculator determines the order for each reactant (0, 1, 2, or fractional) and calculates the rate constant `k` using one of the experiments.

**Output example:**
```
Rate = k[A]¹[B]²
k = 0.045 M⁻²s⁻¹
Overall order: 3
```

---

### 2 — Arrhenius Equation

Two modes:

#### Find Activation Energy (Ea)
Given rate constants k₁ and k₂ at two temperatures T₁ and T₂:

**ln(k₂/k₁) = −(Ea/R) × (1/T₂ − 1/T₁)**

Rearranged to solve for Ea (kJ/mol).

#### Find k₂ at a New Temperature
Given k₁, T₁, T₂, and Ea:

**k₂ = k₁ × exp[−(Ea/R) × (1/T₂ − 1/T₁)]**

All temperatures must be entered in **Kelvin**.

---

### 3 — Half-Life (First Order)

Calculates the half-life of a first-order reaction:

**t½ = ln 2 / k = 0.693 / k**

You can also work backwards — enter the half-life to find k. This relationship only holds for **first-order** reactions; the half-life of 0th and 2nd order reactions depends on concentration and is handled in the Integrated Rate Laws sub-calculator.

---

### 4 — Integrated Rate Laws

Solves for **[A]t** (concentration at time t) or **t** (time to reach a given concentration), for three reaction orders:

| Order | Integrated Law | Linear Plot |
|-------|---------------|-------------|
| 0th | [A]t = [A]₀ − kt | [A] vs t |
| 1st | [A]t = [A]₀ × e^(−kt) | ln[A] vs t |
| 2nd | 1/[A]t = 1/[A]₀ + kt | 1/[A] vs t |

You select the order, enter [A]₀ and k (and either t or [A]t), and the calculator returns the unknown.

Also shows what graph you would plot to confirm linearity for each order — useful for IB data analysis questions.

---

### 5 — Rate Constant Units

Derives the units of k from the overall reaction order, using the requirement that:

**rate = k × [concentration]^n**   must have units of **M/s** (mol/L·s)

| Overall Order | Units of k |
|--------------|-----------|
| 0 | mol L⁻¹ s⁻¹ |
| 1 | s⁻¹ |
| 2 | L mol⁻¹ s⁻¹ |
| 3 | L² mol⁻² s⁻¹ |

Enter the overall order; the calculator returns the derived units.

---

## Notes

- `R = 8.314 J/mol·K` is imported from `constants.py`; Ea calculated via the Arrhenius equation is in **kJ/mol** (converted internally).
- The log method for reaction orders works cleanly when concentrations are scaled by simple integer ratios (typical of IB exam data). Fractional orders can appear if the ratio is not a clean integer.
- The integrated rate laws assume **constant temperature** and a **simple single-step** rate law of the form `rate = k[A]^n`.

---

## See Also

- [[Module-Thermodynamics]] — Activation energy and temperature dependence connect kinetics to thermodynamics via the Arrhenius equation
- [[Module-ICE-Solver]] — Rate and equilibrium are related through the rate constants of forward and reverse reactions
- [[Diagnostics]] — `test_files/run_diagnostics.py` includes kinetics test cases
