# Module: Limiting Reactant Calculator

**File:** `modules/chemistry-calculator/limiting_reactant.py`

---

## What It Does

Given a balanced chemical equation and the starting moles of each reactant, determines:

- Which reactant is the **limiting reactant** (the one that runs out first)
- How many moles of each reactant are **left over** after the reaction
- The **theoretical yield** (moles) of each product

---

## How It Works

1. For each reactant, compute the **mole ratio**: `available moles ÷ stoichiometric coefficient`
2. The reactant with the **smallest mole ratio** is the limiting reactant
3. Use that ratio to calculate how much of each reactant is consumed, and how much of each product forms

---

## Example

**Reaction: 2 H₂ + O₂ → 2 H₂O**  
Starting amounts: 3 mol H₂, 2 mol O₂

```
Mole ratios:
  H₂: 3 / 2 = 1.5
  O₂: 2 / 1 = 2.0

Limiting Reactant: H2

Leftover Reactants:
  H2: 0.00 mol remaining
  O2: 0.50 mol remaining

Theoretical Yield of Products:
  H2O: 3.00 mol
```

---

## Notes

- You enter reactant and product names, their stoichiometric coefficients, and the available moles of each reactant.
- The module only works in **moles** — convert from grams first using the [[Module-Mole-Conversions]] module if needed.
- Theoretical yield is given in moles; to convert to grams multiply by molar mass.
- See [[Module-Percentage-Yield]] to go from theoretical yield to actual/percent yield.
