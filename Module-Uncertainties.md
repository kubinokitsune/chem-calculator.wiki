# Module: Uncertainties & Significant Figures

**File:** `modules/chemistry-calculator/uncertainties.py`  
**Syllabus:** Tools / the internal assessment

---

## The rules it follows

| Situation | Rule |
|-----------|------|
| Adding or subtracting | **Absolute** uncertainties add |
| Multiplying or dividing | **Percentage** uncertainties add |
| Raising to a power *n* | Percentage uncertainty × \|n\| |
| Comparing with a literature value | % error = \|experimental − accepted\| ÷ \|accepted\| × 100 |

---

## What It Does

- absolute ↔ percentage uncertainty, and the value written as `0.0824 ± 0.0005`
- combining measurements (adding/subtracting, multiplying/dividing, powers)
- percentage error against an accepted value
- rounding to significant figures, and counting the significant figures in a written number

---

## Examples

**A burette reading:** 24.80 ± 0.05 cm³ minus 1.20 ± 0.05 cm³
```
Value = 23.60 cm³
Absolute uncertainties add: 0.05 + 0.05 = ± 0.10 cm³
```

**Moles from a titration:** 0.100 mol dm⁻³ (± 0.5 %) × 25.0 cm³ (± 0.2 %)
```
Value = 2.50 × 10⁻³ mol
Percentages add: 0.5 + 0.2 = 0.7 %  →  ± 0.0175 × 10⁻³ mol
```

**Percentage error:** experimental 1.23, accepted 1.20 → **2.5 %**

---

## Notes

- The uncertainty is quoted to 1 significant figure, and the value is rounded to the same decimal place — the usual convention in an IA.
- Percentage error measures **accuracy** (how close to the true value); uncertainty measures **precision**.
- The web page has a separate significant-figure setting that rounds every answer — see [[Web-UI]].
