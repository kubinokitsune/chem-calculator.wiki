# Diagnostics — Automated Test Suite

**File:** `modules/chemistry-calculator/run_diagnostics.py`

---

## What It Does

A self-contained test suite that validates every function across all 13 calculator modules. Runs fully automatically — no user input needed. Prints a pass/fail result for each test case and a final summary.

---

## How to Run

```bash
cd modules/chemistry-calculator
python run_diagnostics.py
```

Sample output:
```
============================================================
  1. MOLE CONVERSIONS
============================================================
  [PASS] mass_to_moles: 18g water (MM=18)
  [PASS] moles_to_mass: 2 mol × 18 g/mol
  [PASS] moles_to_particles: 1 mol
  ...

============================================================
  DIAGNOSTIC COMPLETE
============================================================
  Total tests : 92
  Passed      : 92
  Failed      : 0

  All tests passed!
```

---

## Coverage

| Section | What is tested |
|---------|---------------|
| Mole Conversions | All 6 conversions + roundtrip |
| Empirical Formula | H₂O, CH₄, glucose (CH₂O), display, error on unknown element |
| Percent Composition | H₂O, NaCl, Ca(OH)₂, Al₂(SO₄)₃, percent sum = 100%, bad formula error |
| Volume-Mass Conversions | mass→vol, vol→mass, density, roundtrip |
| Oxidation Numbers | Pure element, NaCl, H₂O, KMnO₄ (Mn=+7), H₂SO₄ (S=+6), Cr₂O₃ (Cr=+3), peroxide, ions, verification sum |
| Atom Economy | CH₄+O₂→H₂O, H₂+Cl₂→HCl (100%), molar mass checks |
| Ionic Bonding | Na-Cl (ionic), H-O (polar covalent), C-H (nonpolar), formula writer for CaCl₂, NaCl, Al₂O₃, MgO, Fe₂O₃, error on bad charge |
| Percentage Yield | % yield, actual yield, theoretical yield, roundtrip |
| Gas Laws | Ideal gas (all 4 vars), combined gas law, molar volume, Graham's law, Dalton's law |
| Acid-Base | pH/pOH/[H⁺]/[OH⁻] conversions, pH+pOH=14 invariant, strong acid/base, weak acid/base with approx + quadratic, Ka/Kb/pKa/pKb, pKa+pKb=14, Henderson-Hasselbalch buffer, identifier (6 cases), titration (3 modes), equivalence point descriptions |

---

## Design

- Uses two helper functions: `check(label, got, expected, tol)` for numeric/equality checks, and `check_raises(label, fn, exc_type)` for error-handling tests.
- Tolerance is `1e-6` by default, tighter (`1e-9` or `1e-10`) for pure math operations, and looser (`0.1`) for values compared against real-world measurements.
- Each section is clearly labelled so failures are easy to locate.
- Exit behaviour: prints all failures at the end even if tests pass mid-run, so you see everything at once.

---

## Notes

- The diagnostics file is separate from the `tests/test_calculator.py` file, which uses `pytest`. The diagnostic runner has no external dependencies — just Python standard library.
- If a module import fails (e.g. `sympy` not installed), that section's tests will fail with an import error rather than silently skipping — so the output always tells you exactly what's broken.
