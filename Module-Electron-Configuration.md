# Module: Electron Configuration

**File:** `modules/chemistry-calculator/electron_config.py`  
**Syllabus:** S1.3 — electron configurations

---

## What It Does

Writes the electron configuration of any element (1–118) or ion, in full and in
noble-gas shorthand, and says how many outer electrons it has.

Sub-levels are filled in the **Madelung (n + l) order**:

```
1s 2s 2p 3s 3p 4s 3d 4p 5s 4d 5p 6s 4f 5d 6p 7s 5f 6d 7p
```

---

## Examples

| Input | Full configuration | Shorthand |
|-------|--------------------|-----------|
| C | 1s² 2s² 2p² | [He] 2s² 2p² |
| Ca | 1s² 2s² 2p⁶ 3s² 3p⁶ 4s² | [Ar] 4s² |
| Fe | 1s² 2s² 2p⁶ 3s² 3p⁶ 3d⁶ 4s² | [Ar] 3d⁶ 4s² |
| Fe²⁺ | 1s² 2s² 2p⁶ 3s² 3p⁶ 3d⁶ | [Ar] 3d⁶ |
| Fe³⁺ | 1s² 2s² 2p⁶ 3s² 3p⁶ 3d⁵ | [Ar] 3d⁵ |
| Cl⁻ | 1s² 2s² 2p⁶ 3s² 3p⁶ | [Ne] 3s² 3p⁶ |

You can type the symbol (`Fe`), the name (`iron`) or the atomic number (`26`).

---

## The two rules that catch people out

- **Chromium and copper are exceptions.** A half-full or full d sub-level is more
  stable, so one 4s electron moves across: Cr is [Ar] 3d⁵ 4s¹ and Cu is [Ar] 3d¹⁰ 4s¹.
  (The same happens for Nb, Mo, Ru, Rh, Ag, Pt and Au.)
- **Ions lose electrons from the highest main level first.** For transition metals
  the **4s** electrons go before the 3d ones — which is why Fe²⁺ is 3d⁶, not 3d⁴ 4s².

---

## Notes

- A charge that would remove every electron is rejected.
- The output also says how many s and p electrons are in the outer level, plus any d electrons.

## See Also

- [[Module-Periodic-Table]] · [[Module-Ionic-Bonding]]
