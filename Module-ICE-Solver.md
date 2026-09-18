# Module 15 — Equilibrium & ICE Table Solver

**File:** `modules/chemistry-calculator/ice_solver.py`
**Entry point:** `ice_solver_menu()`

---

## Overview

This module handles chemical equilibrium calculations. The centrepiece is an ICE (Initial-Change-Equilibrium) table builder that can solve for the equilibrium concentration `x` even when the resulting polynomial has no simple closed-form solution. It also includes a Kc ↔ Kp converter, a Q vs K reaction direction tool, and a Le Chatelier's principle predictor.

---

## Sub-Calculators

### 1 — ICE Table Builder

Builds an ICE table for a reaction of the form `aA + bB ⇌ cC + dD` and solves for the unknown change `x`.

**How it works:**

1. You enter the balanced equation coefficients and initial concentrations.
2. The calculator sets up equilibrium expressions in terms of `x`.
3. It substitutes those expressions into the Kc expression.
4. If x is small (< 5 % of the initial concentrations), the **5 % approximation** is applied.
5. If the approximation fails or the polynomial has no simple root, a **bisection method** is used to numerically solve for x to high precision.

**Output:** equilibrium concentrations of all species, with the full ICE table displayed.

---

### 2 — Kc ↔ Kp Converter

Converts between the concentration equilibrium constant Kc and the pressure equilibrium constant Kp:

**Kp = Kc × (RT)^Δn**

Where:
- `R` = 0.08206 L·atm/mol·K
- `T` = temperature in Kelvin
- `Δn` = moles of gaseous products − moles of gaseous reactants

You enter Kc (or Kp), temperature, and Δn, and the calculator returns the other constant.

---

### 3 — Q vs K Comparison

Determines the direction a reaction will shift to reach equilibrium by comparing the **reaction quotient Q** to the equilibrium constant K.

| Comparison | Shift Direction |
|-----------|----------------|
| Q < K | Shifts forward (toward products) |
| Q > K | Shifts backward (toward reactants) |
| Q = K | Already at equilibrium |

You enter the current concentrations and the value of K; the calculator computes Q and tells you which way the reaction shifts.

---

### 4 — Le Chatelier's Principle Predictor

Predicts how an equilibrium will respond to a disturbance. Covers all four types:

#### Concentration Change
Enter which species is increased or decreased. The calculator identifies whether it is a reactant or product and tells you the direction of shift.

#### Pressure Change (via volume)
For gaseous equilibria. Compare Δn (gas) on each side:
- Increase pressure (decrease volume) → shifts to the side with **fewer moles of gas**
- Decrease pressure (increase volume) → shifts to the side with **more moles of gas**
- If Δn = 0, no shift occurs

#### Temperature Change
Enter whether the forward reaction is exothermic or endothermic:
- **Exothermic (ΔH < 0):** increasing T shifts backward; decreasing T shifts forward
- **Endothermic (ΔH > 0):** increasing T shifts forward; decreasing T shifts backward
- Note: temperature changes also change the **value of K**

#### Catalyst Added
A catalyst speeds up both forward and reverse reactions equally — it does **not** shift the equilibrium position or change K. The calculator confirms this.

---

## Notes

- The bisection solver narrows x until it can't get any closer in floating point (up to 1 100 steps). Because Q rises steadily from 0 (a product used up) to infinity (a reactant used up), the answer is always bracketed — so very small K (10⁻³⁰) and very large K both work.
- Reactions that start with **only products** now shift in reverse correctly (x < 0). If a reactant and a product both start at zero, nothing can happen and a clear error is given.
- With a reactant at zero and products present, Q is infinite; the web API sends this as `null` because browsers can't read `Infinity` in JSON.
- In the web UI the *Tool* dropdown chooses ICE table, **Q vs K**, **Le Chatelier** or **Kc ↔ Kp**.
- Kc and Kp expressions only include **aqueous and gaseous** species (pure solids and liquids are omitted, as per IB convention).
- The `R_ATM` constant (0.08206 L·atm/mol·K) used here comes from `constants.py`.

---

## See Also

- [[Module-Thermodynamics]] — ΔG° = −RT ln K links Gibbs energy to equilibrium
- [[Module-Acid-Base]] — Ka and Kb are specialised equilibrium constants
- [[Diagnostics]] — `test_files/test_ice_solver.py` has automated tests for this module
