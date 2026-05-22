# Module: Mole Conversions

**File:** `modules/chemistry-calculator/mole_conversions.py`

---

## What It Does

Converts between the four main ways of expressing an amount of substance in chemistry:

- **Mass** (grams)
- **Moles** (mol)
- **Particles** (atoms or molecules)
- **Volume** at STP (litres)

---

## Conversions Available

| Option | From | To | Formula used |
|--------|------|----|--------------|
| 1 | Mass (g) | Moles | `n = m / M` |
| 2 | Moles | Mass (g) | `m = n × M` |
| 3 | Moles | Particles | `N = n × 6.022 × 10²³` |
| 4 | Particles | Moles | `n = N / 6.022 × 10²³` |
| 5 | Moles | Volume at STP (L) | `V = n × 22.4` |
| 6 | Volume at STP (L) | Moles | `n = V / 22.4` |

### Constants used
- **Avogadro's number:** 6.022 × 10²³ particles/mol
- **Molar volume at STP:** 22.4 L/mol

---

## Example

**Mass to Moles — water (H₂O, molar mass = 18.015 g/mol)**

```
Enter mass (g): 36
Enter molar mass (g/mol): 18.015
Moles: 1.9983 mol
```

---

## Notes

- Molar mass must be entered manually — look it up from the [[Module-Periodic-Table]] or [[Module-Percent-Composition]] module.
- The STP volume of 22.4 L/mol applies to ideal gases at 0 °C and 1 atm. Some IB questions use 22.7 L/mol at STP (0 °C, 100 kPa) — keep this in mind.
- This module is also called by the [[Module-Equation-Balancer]] for optional mole conversion steps after balancing.
