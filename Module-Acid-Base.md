# Module: Acid-Base Chemistry Calculator

**File:** `modules/chemistry-calculator/acid_base.py`

---

## What It Does

The most comprehensive module in the calculator. Covers the full IB acid-base topic: pH calculations, dissociation constants, buffer chemistry, and titrations.

---

## Sub-calculators

### 1. pH / pOH / [H⁺] / [OH⁻] Converter

Given any one of the four values, calculates all the others using:

```
pH + pOH = 14  (at 25°C)
[H⁺] = 10^(-pH)
[OH⁻] = 10^(-pOH)
Kw = [H⁺][OH⁻] = 1.0 × 10⁻¹⁴
```

Also tells you whether the solution is acidic, basic, or neutral.

---

### 2. Strong Acid / Base pH

- **Strong acid:** `[H⁺] = C` → `pH = -log(C)`
- **Strong base:** `[OH⁻] = C` → `pOH = -log(C)` → `pH = 14 - pOH`

Includes a list of common strong acids (HCl, HBr, HI, HNO₃, H₂SO₄, HClO₄) and strong bases (NaOH, KOH, Ca(OH)₂, Ba(OH)₂, etc.).

---

### 3. Weak Acid / Base pH

Uses the approximation `[H⁺] ≈ √(Ka × C)` first, but automatically falls back to the quadratic formula if the 5% rule fails:

```
Approximation valid if: x/C ≤ 0.05  (x < 5% of C)

Quadratic (when needed):
x² + Ka·x − Ka·C = 0
x = (−Ka + √(Ka² + 4·Ka·C)) / 2
```

Same logic applies to weak bases using Kb.

**Example — acetic acid (Ka = 1.8×10⁻⁵, C = 0.1 mol/L):**
```
x = √(1.8e-5 × 0.1) = 1.342e-3 mol/L
x/C = 1.34% < 5% → approximation valid
pH = -log(1.342e-3) = 2.872
```

---

### 4. Ka / Kb / pKa / pKb Converter

Converts between any combination of Ka, Kb, pKa, pKb using:

```
pKa = -log(Ka)
pKb = -log(Kb)
Ka × Kb = Kw = 1.0 × 10⁻¹⁴
pKa + pKb = 14
```

---

### 5. Buffer pH — Henderson-Hasselbalch

```
pH = pKa + log([A⁻] / [HA])
```

Two modes:
1. **Calculate pH** from known concentrations of weak acid and conjugate base
2. **Find the ratio** [A⁻]/[HA] needed to achieve a target pH

---

### 6. Acid / Base Identifier

Enter a formula and it identifies the substance as:

| Result | Examples |
|--------|---------|
| Strong acid | HCl, HBr, HNO₃, H₂SO₄, HClO₄ |
| Strong base | NaOH, KOH, Ca(OH)₂, Ba(OH)₂ |
| Amphoteric | H₂O, HCO₃⁻, HSO₄⁻ |
| Neutral salt | NaCl, KNO₃ |
| Likely weak acid | Any formula starting with H not in the strong list |
| Likely weak base | Any formula ending in OH not in the strong list |

---

### 7. Titration Calculator

Three calculations:

1. **Unknown concentration** — given titrant concentration and volume at equivalence point, find the concentration of the unknown solution
2. **Volume of titrant needed** — given both concentrations, find the volume required to reach equivalence
3. **Equivalence point pH description** — predicts whether the equivalence point pH will be acidic, basic, or neutral based on the acid/base types

| Titration type | Equivalence point |
|---------------|------------------|
| Strong acid + Strong base | pH ≈ 7 |
| Weak acid + Strong base | pH > 7 (basic) |
| Strong acid + Weak base | pH < 7 (acidic) |

---

## Notes

- All calculations assume **25°C** (Kw = 1.0×10⁻¹⁴). At other temperatures Kw changes.
- **pH of salt solutions:** CH₃COONa (salt of a weak acid) is basic — Kb = Kw/Ka, [OH⁻] = √(Kb·C); NH₄Cl (salt of a weak base) is acidic — Ka = Kw/Kb.
- **pKa from half-equivalence:** half way to the equivalence point [HA] = [A⁻], so pH = pKa.
- **Titration** is on the web page: enter the titrant concentration, the volumes in cm³ and the mole ratio (e.g. H₂SO₄ + 2NaOH → 1 : 2) to get the unknown concentration or the volume needed, plus the equivalence-point pH.
- The identifier accepts lower-case formulas (`hno3`), recognises carboxylic acids (CH₃COOH is an acid, not a base) and common weak bases (NH₃, amines).
- The weak acid/base solver handles most IB-level problems. For polyprotic acids (H₂SO₄ second dissociation, H₃PO₄, etc.), only the first dissociation is modelled.
- The Acid-Base module does not yet have a web UI route — it is CLI only for now.
