# Module: Isotopes & Relative Atomic Mass

**File:** `modules/chemistry-calculator/isotopes.py`  
**Syllabus:** S1.2 — isotopes and mass spectra

---

## What It Does

**1. Ar from isotope abundances**

```
Ar = Σ(isotope mass × abundance) ÷ Σ(abundance)
```

Abundances can be percentages **or** raw peak heights from a mass spectrum — the
total is divided out either way, and the percentages are worked out for you.

**2. Abundances from Ar** (two isotopes)

```
Ar = [x·m₁ + (100 − x)·m₂] ÷ 100   →   x = 100(Ar − m₂) ÷ (m₁ − m₂)
```

---

## Examples

**Chlorine**
```
34.969 (75.77 %) and 36.966 (24.23 %)
Ar = (34.969 × 75.77 + 36.966 × 24.23) ÷ 100 = 35.4529   → 35.45
```

**Copper, working backwards from Ar = 63.546**
```
isotopes 62.930 and 64.928
x = 100(63.546 − 64.928) ÷ (62.930 − 64.928) = 69.17 %
so 69.17 % Cu-63 and 30.83 % Cu-65
```

---

## Notes

- At least two isotopes are needed.
- An Ar that does not lie between the two isotope masses is rejected — that would be impossible.
- Peak heights are fine: [(10, 1), (11, 3)] gives the same answer as 25 % and 75 %.

## See Also

- [[Module-Periodic-Table]] · [[Module-Mole-Conversions]]
