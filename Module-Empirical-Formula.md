# Module: Empirical Formula Calculator

**File:** `modules/chemistry-calculator/Empirical_Formula_Calculator.py`

---

## What It Does

Calculates the **empirical formula** of a compound from the mass (or percentage by mass) of each element present.

The empirical formula is the simplest whole-number ratio of atoms in a compound — for example, glucose (C₆H₁₂O₆) has an empirical formula of CH₂O.

---

## How It Works

1. **Convert masses to moles** — divide each element's mass by its molar mass
2. **Normalize** — divide all mole values by the smallest one to get ratios
3. **Convert to whole numbers** — uses Python's `fractions.Fraction` with LCM of denominators to find the smallest integer ratio (handles cases like 1:1.5 → 2:3)
4. **Return the formula** as a dictionary of `{element: subscript}`

The molar mass table covers all 118 elements.

---

## Example

**Find the empirical formula of a compound that is 40% C, 6.7% H, 53.3% O by mass.**

```
Enter the number of different elements: 3
Enter element symbol #1: C
Enter mass or percent of C: 40
Enter element symbol #2: H
Enter mass or percent of H: 6.7
Enter element symbol #3: O
Enter mass or percent of O: 53.3

Empirical Formula: CH2O
```

---

## Notes

- Input can be grams or percentages — the math is identical since both give mole ratios.
- Element symbols must match standard notation (e.g. `Fe`, not `fe` or `FE`). The menu automatically capitalizes the first letter.
- For molecular formula, divide the molecular mass by the empirical formula mass to get the multiplier — that step is done manually for now.
