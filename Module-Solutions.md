# Module: Solutions (concentration & dilution)

**File:** `modules/chemistry-calculator/solutions.py`  
**Syllabus:** S1.4 — the mole and solutions

---

## What It Does

The concentration calculations that appear in almost every IB paper and practical.

| Tool | Formula |
|------|---------|
| Concentration from moles | `c = n / V` |
| Moles from concentration | `n = c × V` |
| Volume needed | `V = n / c` |
| Concentration from a mass of solute | `c = (m ÷ M) ÷ V` |
| Mass for a standard solution | `m = c × V × M` |
| g dm⁻³ ↔ mol dm⁻³ | `× M` or `÷ M` |
| Dilution | `c₁V₁ = c₂V₂` |
| ppm (dilute aqueous) | mg of solute per dm³ |

Volumes can be entered in **cm³, dm³, mL, L or m³** — they are converted for you
(1 dm³ = 1000 cm³ = 1 L). Where a molar mass is needed you can type the **formula**
(`NaCl`) instead of the number.

---

## Examples

**0.0500 mol in 250 cm³**
```
V = 250 cm³ = 0.250 dm³
c = n / V = 0.0500 ÷ 0.250 = 0.200 mol dm⁻³
```

**Making a standard solution:** 250 cm³ of 0.100 mol dm⁻³ NaCl
```
m = c × V × M = 0.100 × 0.250 × 58.44 = 1.461 g
```
Weigh that out, dissolve it, and make up to the mark.

**Dilution:** how much 2.00 mol dm⁻³ stock makes 100 cm³ of 0.250 mol dm⁻³?
```
V₁ = c₂V₂ / c₁ = (0.250 × 100) ÷ 2.00 = 12.5 cm³
Water to add = 87.5 cm³        Dilution factor = 8×
```

---

## Notes

- Zero or negative volumes, concentrations and masses are rejected with a clear message.
- ppm assumes a dilute aqueous solution, where 1 dm³ of solution ≈ 1 kg.
- The dilution tool also tells you the volume of water to add and the dilution factor.

## See Also

- [[Module-Mole-Conversions]] · [[Module-Acid-Base]] (titration) · [[Module-Percent-Composition]]
