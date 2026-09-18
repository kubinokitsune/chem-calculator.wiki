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
- Element symbols can be typed in lower case (`fe`, `c`) — they are capitalised automatically.
- Ratios are turned into whole numbers by finding the smallest multiplier (1–12) that puts every ratio within 0.1 of a whole number, so noisy lab data still gives the right formula (e.g. Fe 72.4 %, O 27.6 % → ratio 1 : 1.33 → ×3 → **Fe₃O₄**). The web UI shows this multiplier step.
- A mass of zero (or negative) is rejected with a clear message.
- **Molecular formula:** give the empirical formula and the molecular mass and it works out n = Mr ÷ empirical mass (CH₂O with Mr 180.16 → C₆H₁₂O₆).
- **Combustion analysis:** enter the masses of CO₂ and H₂O produced (and the sample mass) and it finds the empirical formula, working out oxygen by difference. If C and H account for the whole sample it says so rather than inventing a stray oxygen.
- For molecular formula, divide the molecular mass by the empirical formula mass to get the multiplier — that step is done manually for now.
