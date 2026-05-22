# Module: Atom Economy Calculator

**File:** `modules/chemistry-calculator/atom_economy_calculator.py`

---

## What It Does

Calculates the **atom economy** of a chemical reaction — a green chemistry metric that measures what percentage of the reactant atoms end up in the desired product, rather than being wasted as by-products.

---

## Formula

```
Atom Economy (%) = (MW of desired product × its coefficient)
                   ─────────────────────────────────────────── × 100
                   Sum of (MW × coefficient) for ALL reactants
```

A high atom economy means less waste. 100% means every atom from the reactants ends up in the desired product (ideal).

---

## How It Works

1. Parse each reactant formula using the shared parser from [[Module-Percent-Composition]] to get molar masses
2. Multiply each molar mass by its stoichiometric coefficient
3. Sum all reactant contributions
4. Divide the desired product's weighted molar mass by the total and multiply by 100

---

## Example

**CH₄ + 2 O₂ → CO₂ + 2 H₂O, desired product: H₂O**

```
Reactant #1: CH4, coefficient: 1
Reactant #2: O2,  coefficient: 2
Desired product: H2O, coefficient: 2

Atom Economy Results
----------------------------------------
  Desired product (H2O):
    Molar mass            : 18.015 g/mol
    Coefficient           : 2
    MW x coeff            : 36.030 g/mol

  Total reactant MW x coeff : 80.040 g/mol
  Atom Economy              : 45.02%

  [NOTE] Low atom economy - significant by-products.
```

---

## Interpretation

| Atom Economy | Interpretation |
|-------------|----------------|
| 100% | Ideal — no waste atoms |
| ≥ 70% | Good |
| < 70% | Low — significant by-products |

---

## Notes

- The module uses the stoichiometrically **balanced** equation. Make sure your coefficients are correct first — use [[Module-Equation-Balancer]] if needed.
- Only the **desired product** is specified. Any other products are implicitly treated as waste.
