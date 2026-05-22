# Module: Periodic Table

**File:** `modules/chemistry-calculator/Periodic_table.py`

---

## What It Does

An interactive element lookup — find any element by name, symbol, or atomic number and get its basic properties.

---

## Data Returned per Element

| Field | Example (Iron) |
|-------|---------------|
| Atomic number | 26 |
| Symbol | Fe |
| Name | Iron |
| Atomic weight | 55.845 g/mol |

---

## Lookup Methods

| Type | Example input |
|------|--------------|
| By symbol | `Fe`, `Au`, `Na` |
| By name | `iron`, `gold`, `sodium` |
| By atomic number | `26`, `79`, `11` |

---

## Example

```
Search by: symbol
Query: Au

Atomic Number : 79
Symbol        : Au
Name          : Gold
Atomic Weight : 196.97 g/mol
```

---

## Notes

- Name lookup is case-insensitive.
- The atomic weights in this module match those used in the molar mass table in [[Module-Percent-Composition]] and [[Module-Empirical-Formula]] — they are consistent across the whole project.
- This module is also called by the [[Web-UI]] via the `/api/periodic` endpoint.
