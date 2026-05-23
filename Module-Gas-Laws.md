# Module: Gas Laws Calculator

**File:** `modules/chemistry-calculator/gas_laws.py`

---

## What It Does

Covers the four main gas law topics from IB Chemistry, all in one module. Solves for any unknown variable given the rest.

---

## Sub-calculators

### 1. Ideal Gas Law — `PV = nRT`

Solves for any one of the four variables:

| Solve for | Formula | Units |
|-----------|---------|-------|
| Pressure P | `P = nRT / V` | atm |
| Volume V | `V = nRT / P` | L |
| Moles n | `n = PV / RT` | mol |
| Temperature T | `T = PV / nR` | K |

**Constant used:** R = 0.08206 L·atm / (mol·K)

**Example — volume of 1 mol at STP (0 °C, 1 atm):**
```
n=1, T=273.15 K, P=1 atm
V = 1 × 0.08206 × 273.15 / 1 = 22.41 L
```

---

### 2. Combined Gas Law — `P₁V₁/T₁ = P₂V₂/T₂`

Useful when the amount of gas (n) is constant but P, V, or T changes. Solves for P₂, V₂, or T₂.

**Example:**
```
P1=1 atm, V1=10 L, T1=300 K, V2=5 L, T2=300 K
→ P2 = 2 atm
```

---

### 3. Molar Volume

| Option | Description |
|--------|-------------|
| Moles → Volume at STP | Uses 22.4 L/mol |
| Volume at STP → Moles | Inverse |
| Molar volume at any T and P | Uses `V = RT/P` |

---

### 4. Graham's Law of Effusion

```
rate₁ / rate₂ = √(M₂ / M₁)
```

Solves for the rate ratio, or finds an unknown molar mass given the other.

**Example — H₂ vs O₂:**
```
M1=2 g/mol (H2), M2=32 g/mol (O2)
rate1/rate2 = √(32/2) = 4.0
H2 effuses 4× faster than O2
```

---

### 5. Dalton's Law of Partial Pressures

```
P_total = P₁ + P₂ + P₃ + ...
Pᵢ = P_total × xᵢ
```

Calculates total pressure from partial pressures, partial pressure from mole fraction, or mole fraction of a gas in a mixture.

---

## Notes

- All temperatures must be in **Kelvin** (K = °C + 273.15).
- Pressures are in **atm** throughout.
- The 22.4 L/mol molar volume is at 0 °C and 1 atm. Some IB syllabi use 22.7 L/mol at 0 °C and 100 kPa — check which your course uses.
- The Gas Laws module does not yet have a web UI route — it is CLI only for now.
