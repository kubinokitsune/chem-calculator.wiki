# Module: Volume ↔ Mass Conversions

**File:** `modules/chemistry-calculator/volume_mass_conversions.py`

---

## What It Does

Converts between **volume** and **mass** of a substance using its **density**, and can also calculate density from known mass and volume.

---

## Conversions Available

| Option | Input | Output | Formula |
|--------|-------|--------|---------|
| Mass → Volume | mass (g), density (g/mL) | volume (mL) | `V = m / ρ` |
| Volume → Mass | volume (mL), density (g/mL) | mass (g) | `m = V × ρ` |
| Density | mass (g), volume (mL) | density (g/mL) | `ρ = m / V` |

---

## Example

**What volume does 250 g of ethanol occupy? (density = 0.789 g/mL)**

```
Conversion type: mass_to_volume
Mass (g): 250
Density (g/mL): 0.789

Result: 316.8567 mL
```

---

## Notes

- Density must be greater than zero — the module checks for this and returns an error if not.
- Density values for common substances (water = 1.00 g/mL, ethanol ≈ 0.789 g/mL, etc.) need to be entered manually.
- Units are in **mL** for volume and **g** for mass throughout. Convert to litres as needed (1 L = 1000 mL).
