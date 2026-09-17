# Module: Percent Composition Calculator

**File:** `modules/chemistry-calculator/percent_composition_calculator.py`

---

## What It Does

Given a chemical formula, calculates:

- The **molar mass** of the compound (g/mol)
- The **percent by mass** of each element

---

## Formula Parser

This module contains the most technically complex piece of the project: a full recursive formula parser that handles:

- Simple formulas: `H2O`, `NaCl`, `Fe2O3`
- Nested parentheses, brackets, braces: `Ca(OH)2`, `Al2(SO4)3`, `[Cu(NH3)4]SO4`
- Hydrates with middle-dot notation: `CuSO4·5H2O`, `CuSO4*5H2O`
- Leading multipliers: `2H2O`

The parser is shared across multiple other modules (oxidation numbers, atom economy) via import.

---

## Example

```
Enter chemical formula: Ca(OH)2

Formula: Ca(OH)2
Molar Mass: 74.093 g/mol

Element  Percent by mass
-------------------------
O        43.18 %
Ca       54.09 %
H         2.72 %
```

---

## Notes

- Lower-case input is capitalised automatically (`nh4cl` → NH₄Cl, `hno3` → HNO₃). Where a pair of letters could be one element or two, the common reading is used (`co2` → CO₂, `nh3` → NH₃, `hcn` → HCN); type capitals for the rare element (`CoCl2`).
- Hydrates can be written with `·`, `*` or `.` (`CuSO4.5H2O`).
- Unmatched brackets such as `Ca(OH` are rejected.
- Unknown elements (anything not in the 118-element table) will raise a `FormulaError` with a clear message
- The percent values always sum to 100% — useful for cross-checking empirical formula inputs in [[Module-Empirical-Formula]]
