# Module: Percentage Yield Calculator

**File:** `modules/chemistry-calculator/percentage_yield_calculator.py`

---

## What It Does

Solves for any one of the three yield values when the other two are known:

- **Percentage yield** (%)
- **Actual yield** (g) — what you actually collected in the lab
- **Theoretical yield** (g) — the maximum possible from the [[Module-Limiting-Reactant]] calculation

---

## Formulas

```
Percentage yield (%) = (actual yield / theoretical yield) × 100

Actual yield (g)     = (percentage yield / 100) × theoretical yield

Theoretical yield (g) = actual yield / (percentage yield / 100)
```

---

## Example

**A reaction has a theoretical yield of 8.50 g. You collected 6.23 g in the lab. What is the percentage yield?**

```
Type: percent
Actual yield (a): 6.23
Theoretical yield (b): 8.50

Result: 73.2941 %
```

---

## Warnings

If percentage yield > 100%, the module flags it:

```
Warning: Yield > 100% suggests impurities or measurement error.
```

---

## Notes

- Theoretical yield is usually calculated first using [[Module-Limiting-Reactant]] (in moles) and then converted to grams by multiplying by molar mass.
- A yield above 100% is physically impossible in a pure reaction — it means the collected product contains impurities, the measurements are wrong, or an incomplete reaction was stopped early.
- This is one of the most common calculation types in IB Chemistry practical work.
