# Module: Equation Balancer

**File:** `modules/chemistry-calculator/equation_balancer.py`  
**Dependency:** `sympy`

---

## What It Does

Balances **molecular equations, ionic equations and half-equations**. For redox reactions in solution it can add the H⁺/H₂O (acidic) or OH⁻/H₂O (basic) that the equation needs.

```
H2 + O2 -> H2O                                   →  2H2 + O2 → 2H2O
MnO4^- + Fe^2+ -> Mn^2+ + Fe^3+   (acidic)       →  MnO4⁻ + 5Fe²⁺ + 8H⁺ → Mn²⁺ + 5Fe³⁺ + 4H2O
MnO4- + I- -> MnO2 + I2           (basic)        →  2MnO4⁻ + 6I⁻ + 4H2O → 2MnO2 + 3I2 + 8OH⁻
Fe^3+ + e- -> Fe^2+                              →  Fe³⁺ + e⁻ → Fe²⁺
KMnO4 + H2O2 + H2SO4 -> K2SO4 + MnSO4 + O2 + H2O →  2KMnO4 + 5H2O2 + 3H2SO4 → K2SO4 + 2MnSO4 + 5O2 + 8H2O
```

---

## How It Works

1. **Linear algebra.** Each element is a row of a matrix, plus one row for **total charge**; each species is a column (reactants negative, products positive). The balanced coefficients are the **null space** of that matrix (`sympy.Matrix.nullspace()`), scaled to the smallest whole numbers.
2. **Acidic / basic solution.** H₂O and H⁺ (or OH⁻) are added as extra columns whose sign is free — a negative result means the species belongs on the product side, zero means it isn't needed.
3. **Half-equation fallback.** Some redox equations have more than one atom balance, because water can "take part" in the redox (e.g. H₂O₂ + MnO₄⁻). In that case the species are split into an oxidation and a reduction half-equation, each balanced the textbook way (other atoms → O with H₂O → H with H⁺ → charge with e⁻; OH⁻ conversion for basic solution), and the halves are combined so the electrons cancel. This also works for full molecular equations such as KMnO₄ + H₂O₂ + H₂SO₄, with or without choosing a medium.
4. If an equation is **really two reactions in one** (e.g. `C + O2 -> CO + CO2`, `Cu + HNO3 -> … NO + NO2`), it is refused with an explanation instead of guessed.

---

## Input Format

- Sides separated by `->` (also accepted: `→`, `⟶`, `=`, `=>`, `⇌`, `<=>`)
- Species separated by ` + ` (spaces recommended when ions are present)
- Lower-case input is fine: `nh3 + o2 -> no + h2o`
- Brackets and hydrates: `Ca(OH)2`, `Fe2(SO4)3`, `CuSO4*5H2O`, `CuSO4.5H2O`
- State symbols `(aq) (s) (l) (g)` are kept in the answer; coefficients you already typed (`2H2O`) are ignored

### Writing charges

| You type | Read as |
|----------|---------|
| `Fe^3+`, `Fe3+`, `Fe+3`, `Fe(3+)`, `Fe 3+`, `Fe³⁺` | Fe³⁺ |
| `MnO4^-`, `MnO4-`, `MnO₄⁻` | MnO₄⁻ |
| `SO4^2-`, `SO42-`, `SO4 2-`, `SO4--` | SO₄²⁻ |
| `NH4+`, `I3-`, `Hg22+`, `O22-` | NH₄⁺, I₃⁻, Hg₂²⁺, O₂²⁻ |
| `e-`, `e^-`, `e⁻` | electron |

Without `^`, the calculator checks a table of ~110 common ions to decide which digits are subscripts and which are the charge. A single element with a charge (`V4+`) is always one ion. If two readings are both possible **and** both balance (only `N3-`: nitride or azide), it uses the likelier one and adds a note telling you to type `N^3-` to be explicit.

---

## Web UI

The **Solution** dropdown chooses *None / Acidic / Basic*. Notes about how charges were read appear as warnings under the answer.

---

## Optional: Mole Conversion (CLI)

For molecular equations, the CLI offers a mole conversion using the balanced coefficients afterwards.

---

## Errors you might see

| Message | Meaning |
|---------|---------|
| *No solution found … Check the charges* | Charge can't balance — add `e-` for a half-equation or choose acidic/basic |
| *more than one independent way to balance it* | Two reactions written as one — split them |
| *some species would need a zero or negative coefficient* | A species is on the wrong side or doesn't belong |
| *X appears on both sides* | Write each species once |

---

## Tests

`test_files/stress_new_features.py` sections B1–B9: 26 hand-checked ionic/redox equations, 12 hard molecular ones, closed-form combustion of every CₓHᵧO_z, generated precipitation / half-equation / displacement families, notation and ordering invariance, and independent atom + charge conservation checks.
