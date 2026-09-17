# Module: Ionic Bonding Calculator

**File:** `modules/chemistry-calculator/ionic_bonding_calculator.py`

---

## What It Does

Two things:

1. **Bond classification** — determines whether a bond between two elements is ionic, polar covalent, or covalent, based on the difference in electronegativity (Pauling scale)
2. **Ionic formula writer** — given a cation and anion with their charges, writes the correct ionic formula using the lowest whole-number ratio

---

## Bond Classification Rules

| Electronegativity difference (Δχ) | Bond type |
|-----------------------------------|-----------|
| Δχ ≥ 1.7 | Ionic |
| 0.4 ≤ Δχ < 1.7 | Polar covalent |
| Δχ < 0.4 | Covalent (non-polar) |

---

## Example 1: Bond Classification

**Na and Cl**

```
Element 1: Na   Electronegativity: 0.93
Element 2: Cl   Electronegativity: 3.16
Difference: 2.23

Bond type: Ionic
```

---

## Example 2: Ionic Formula

**Calcium (Ca²⁺) and phosphate (PO₄³⁻)**

```
Cation: Ca, charge: +2
Anion: PO4, charge: -3

Formula: Ca3(PO4)2
```

The formula writer finds the lowest common multiple of the charges and divides to get the subscripts.

---

## Notes

- Electronegativity values are stored internally for common elements on the Pauling scale.
- The bond classification is a simplified IB-level rule. Real bonding is a spectrum — these cutoffs are guidelines.
- For the formula writer, polyatomic ions (like SO₄²⁻ or NH₄⁺) are treated as a unit — parentheses are added when the subscript is greater than 1: Al³⁺ + SO₄²⁻ → **Al₂(SO₄)₃**, Fe³⁺ + OH⁻ → **Fe(OH)₃**, NH₄⁺ + S²⁻ → **(NH₄)₂S**.
- Element symbols can be typed in lower case.
