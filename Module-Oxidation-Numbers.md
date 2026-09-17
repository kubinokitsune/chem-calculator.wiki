# Module: Oxidation Number Calculator

**File:** `modules/chemistry-calculator/oxidation_number_calculator.py`

---

## What It Does

Determines the oxidation number of every element in a compound or polyatomic ion. Applies the standard IB Chemistry oxidation rules in priority order, then solves algebraically for any single unknown element.

---

## Rules Applied (in order)

| Rule | Description |
|------|-------------|
| 1 | Pure element (O₂, Fe, S₈, ...): always **0** |
| 2 | Fluorine (F): always **−1** |
| 3 | Group 1 metals (Li, Na, K, Rb, Cs): **+1** in compounds |
| 4 | Group 2 metals (Be, Mg, Ca, Sr, Ba): **+2** in compounds |
| 5 | Hydrogen (H): **+1** with nonmetals, **−1** in metal hydrides |
| 6 | Oxygen (O): **−2** normally; **−1** in peroxides |
| 7 | Halogens (Cl, Br, I): **−1** when bonded to less electronegative elements |
| 8 | Sum of all oxidation numbers = overall ionic charge (0 for neutral compounds) |

---

## How It Works

1. Parse the formula using the shared formula parser from [[Module-Percent-Composition]]
2. Assign fixed oxidation states to all known elements
3. If exactly one element remains unknown, solve algebraically: `(charge − known_sum) / count`
4. Verify the result sums to the correct charge

---

## Example

**Find oxidation numbers in KMnO₄ (neutral compound)**

```
Enter formula: KMnO4
Overall ionic charge: 0

Oxidation Numbers in KMnO4  (overall charge = 0)
----------------------------------------
  K   : +1
  Mn  : +7
  O   : -2

Verification: sum = +0  (expected +0)
```

---

## Notes

- Works for compounds and polyatomic ions (enter the charge when prompted).
- Can handle peroxides — the module prompts you if oxygen is present and the formula is not in its known peroxide list.
- Metal hydrides are detected automatically: in NaH, CaH₂ or LiAlH₄ hydrogen is given −1.
- Cl, Br and I are solved as unknowns, so oxoacids work (HClO₄ → Cl +7).
- If more than one element has an unknown oxidation state, the algebraic step cannot solve it and an error is raised. This is a known limitation for complex transition metal compounds.
