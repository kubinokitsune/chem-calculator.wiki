# Module: Equation Balancer

**File:** `modules/chemistry-calculator/equation_balancer.py`  
**Dependency:** `sympy`

---

## What It Does

Takes an unbalanced chemical equation and returns the correct stoichiometric coefficients for all reactants and products.

---

## How It Works

Rather than trial-and-error, the balancer uses **linear algebra**:

1. Each unique element becomes a row in a matrix
2. Each compound (reactant or product) becomes a column
3. Reactant atom counts are entered as **negative**, product counts as **positive**
4. Finding balanced coefficients = finding the **null space** of the matrix
5. `sympy.Matrix.nullspace()` solves this exactly
6. Coefficients are scaled to the smallest integers using LCM of denominators

This approach always finds the correct answer for any equation that has a unique solution, no matter how complex.

---

## Input Format

```
H2 + O2 -> H2O
```

- Compounds are separated by `+`
- Reactants and products are separated by `->`
- No need to include coefficients — the balancer finds them

---

## Example

```
Enter the unbalanced equation: Fe + O2 -> Fe2O3

[OK] Balanced Equation: 4Fe + 3O2 -> 2Fe2O3
```

---

## Optional: Mole Conversion

After balancing, the module offers to run a mole conversion using the equation's stoichiometry — useful for calculating how many moles of a product form from a given amount of reactant.

---

## Notes

- Requires `sympy` (`pip install sympy`)
- Compounds with polyatomic groups use simple element parsing — complex nested formulas like `Ca(OH)2` should be expanded to `CaO2H2` if the parser doesn't handle them
- If the equation has no valid integer solution, `sympy` will return an empty null space and the module will raise an error
