# Module: Index of Hydrogen Deficiency

**File:** `modules/chemistry-calculator/organic_tools.py`  
**Syllabus:** S3.2 / R3.4 — organic structures and spectroscopy

---

## What It Does

Counts the rings and π bonds in a molecule from its molecular formula:

```
IHD = (2C + 2 + N − H − X) ÷ 2      (X = F, Cl, Br, I; O and S do not count)
```

Each unit is **one ring or one double bond**; a triple bond counts as two.

---

## Examples

| Formula | IHD | What it means |
|---------|-----|---------------|
| C₆H₁₄ (hexane) | 0 | saturated — no rings or double bonds |
| C₆H₁₂ (cyclohexane or hexene) | 1 | one ring **or** one C=C |
| C₃H₆O (propanone) | 1 | the C=O |
| C₂H₂ (ethyne) | 2 | a triple bond |
| C₆H₆ (benzene) | 4 | 3 C=C + 1 ring |
| C₆H₅Cl | 4 | the halogen counts like a hydrogen |
| C₆H₅NO₂ (nitrobenzene) | 5 | the benzene ring plus the N=O |
| C₈H₁₀N₄O₂ (caffeine) | 6 | two rings plus four π bonds |

---

## Notes

- Oxygen and sulfur never change the IHD, because they form two bonds.
- Nitrogen **adds** one to the numerator; halogens count as hydrogens.
- A formula with too many hydrogens for its carbons (C₂H₁₀) is rejected, as is one that would give a half number.

## See Also

- [[Module-Percent-Composition]] · [[Module-Empirical-Formula]]
