# Module: Gas Laws Calculator

**File:** `modules/chemistry-calculator/gas_laws.py`

---

## What It Does

Covers the gas law topics from IB Chemistry and solves for any unknown, **in the units the question uses**.

| Quantity | Units |
|----------|-------|
| Pressure | atm, **kPa**, **Pa**, bar, mmHg |
| Volume | L, **dm³**, mL, **cm³**, **m³** |
| Temperature | **K**, **°C** |

Everything is converted to SI (Pa, m³, K) and solved with **R = 8.314 J K⁻¹ mol⁻¹** (IB data booklet). The worked steps show each conversion.

---

## Sub-calculators

### 1. Ideal Gas Law — `PV = nRT`

Leave the unknown blank and give the other three.

**Example (IB style):** 0.0100 mol of gas at 25.0 °C in 250 cm³
```
V = 250 cm³ = 2.50 × 10⁻⁴ m³,  T = 25.0 °C = 298.15 K
P = nRT / V = 0.0100 × 8.314 × 298.15 / 2.50 × 10⁻⁴
P = 99.15 kPa
```

### 2. Combined Gas Law — `P₁V₁/T₁ = P₂V₂/T₂`

Solves for P₂, V₂ or T₂ (the Python function can solve any of the six). Temperatures are **always converted to kelvin first**, so entering °C gives the right answer.

```
100 kPa, 2.00 dm³, 27 °C  →  150 kPa, 127 °C
V₂ = 1.78 dm³
```

### 3. Gas Mixing

Two samples combined into one container: n₁ and n₂ from PV = nRT, then PV = (n₁ + n₂)RT for the final state. Final T defaults to 298.15 K (25 °C) if left blank.

### 4. Molar Volume

| Option | Description |
|--------|-------------|
| Moles ↔ volume at STP | **22.7 dm³ mol⁻¹** (0 °C, 100 kPa — IB definition) |
| Molar volume at any T and P | `V = RT/P` |

### 5. Graham's Law of Effusion

`rate₁ / rate₂ = √(M₂ / M₁)` — e.g. H₂ vs O₂ → 3.98.

### 6. Dalton's Law of Partial Pressures

`P_total = P₁ + P₂ + …` in whichever pressure unit you choose.

---

## Using it

- **CLI:** after choosing the law, you are asked for the pressure, volume and temperature units (press Enter for atm / L / K).
- **Web UI:** the *Units* row has three dropdowns; the field labels update as you change them.
- **Python:** `ideal_gas_solve("P", V=250, n=0.01, T=25, P_unit="kPa", V_unit="cm3", T_unit="C")`, `combined_gas_solve(...)`, `gas_mixing_solve(...)`. The original atm/L functions (`ideal_gas_find_P` etc.) still exist.

---

## Validation

Rejected with a clear message: zero/negative P, V or n; temperatures at or below absolute zero (including −273.15 °C); unknown units; missing values; NaN/infinite input.

---

## Tests

`test_files/stress_new_features.py` sections A1–A5: hand-worked answers, a round trip through SI for **every** unit combination (14 400 checks), agreement with the original atm functions, random combined/mixing states, and invalid input.
