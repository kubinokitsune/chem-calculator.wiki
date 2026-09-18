# Module: Limiting Reactant Calculator

**File:** `modules/chemistry-calculator/limiting_reactant.py`  
**Function:** `calculate_limiting_reactant(reactants, amounts, products, r_coeffs=None, p_coeffs=None, unit="mol")`

---

## What It Does

Given the reactants, products and the amount of each reactant (**in moles or grams**), it finds:

- the **limiting reactant** (both are listed if the amounts are in the exact ratio)
- how much of each reactant is **left over** (mol and g)
- the **theoretical yield** of every product (mol and g)

Leave **all** coefficients blank and the equation is balanced automatically (ions such as `Fe^3+` work too).

---

## How It Works

1. Balance the equation (or use the coefficients you typed)
2. If amounts are in grams: `n = m / M`
3. For each reactant: `ratio = moles ÷ coefficient`
4. Smallest ratio → limiting reactant
5. Used = coefficient × smallest ratio; leftover = available − used (exactly 0 for the limiting one)
6. Product moles = coefficient × smallest ratio; grams = moles × M

---

## Example

**4.0 g H₂ + 16.0 g O₂ → H₂O** (coefficients left blank)

```
Equation: 2H2 + O2 → 2H2O  (balanced automatically)
Convert masses to moles (n = m / M):
  H2: 4 g ÷ 2.016 g/mol = 1.984 mol
  O2: 16 g ÷ 31.998 g/mol = 0.5 mol
Mole ratios (moles ÷ coefficient):
  H2: 1.984 ÷ 2 = 0.9921
  O2: 0.5 ÷ 1 = 0.5
Smallest ratio → limiting reactant: O2
Left over:          H2: 0.9841 mol (1.984 g)
Theoretical yield:  H2O: 1 mol (18.02 g)
```

---

## Safety checks

Masses are only calculated when **every name is a real formula and the equation balances by atoms and charge** with the coefficients given:

| Situation | Moles mode | Grams mode |
|-----------|-----------|------------|
| Placeholder names (`A`, `B`, `Qa`) | Mole answers only (`B`/`C` are *not* treated as boron/carbon); warning if some names are formulas and some aren't | Refused |
| A wrong coefficient (e.g. `H2 + O2 -> H2O`) | Mole answers for the coefficients given, masses hidden, warning like *"O: 2 on the left, 1 on the right"* | Refused |
| Some coefficients blank, others filled | Refused | Refused |
| Negative / NaN / text amounts, zero coefficients | Refused | Refused |

---

## Using it

- **CLI:** enter formulas, press Enter at each coefficient for auto-balance, then choose `m`oles or `g`rams.
- **Web UI:** *Amounts in* dropdown (mol / g); coefficient boxes show *auto* when blank. After a calculation in grams, **→ % Yield** sends the theoretical yield of a chosen product into the % Yield module.

---

## Tests

`test_files/stress_new_features.py` sections C1–C4: hand-worked IB problems, ~15 000 random property checks (mass conservation, scaling, g ↔ mol agreement, excess reactant doesn't change the yield, near-ties), and every possible single wrong coefficient across 22 equations.

See also [[Module-Percentage-Yield]] and [[Module-Equation-Balancer]].
