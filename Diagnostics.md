# Diagnostics — Automated Test Suites

**Folder:** `modules/chemistry-calculator/test_files/`

All suites run with plain Python, need no user input, and print a pass/fail summary. `test_api.py` and part of `stress_new_features.py` need Flask (`pip install -r requirements.txt`).

---

## How to Run

```bash
cd modules/chemistry-calculator
python test_files/run_diagnostics.py
python test_files/stress_test.py
python test_files/test_ice_solver.py
python test_files/test_thermodynamics.py
python test_files/test_ib_chemistry.py
python test_files/test_api.py
python test_files/stress_new_features.py
python test_files/test_ui.py        # needs playwright (see below)
```

All of these run automatically on every push through GitHub Actions
(`.github/workflows/tests.yml`).

---

## The Suites

| File | Checks | What it covers |
|------|-------:|----------------|
| `run_diagnostics.py` | 169 | Every function across the modules, plus regression checks for fixed bugs (lower-case formulas, brackets/hydrates in the balancer, metal hydrides, ionic formulas with brackets, ICE reverse reactions and tiny K, STP consistency) |
| `stress_test.py` | 492 | Edge cases, error handling and cross-module consistency |
| `test_ice_solver.py` | 78 | ICE solver, Q vs K, Kc ↔ Kp, Le Chatelier |
| `test_thermodynamics.py` | 73 | Calorimetry, Hess, bond enthalpy, ΔH°rxn, Gibbs |
| `test_ib_chemistry.py` | 182 | **IB-style worked problems** by syllabus topic (S1.4, R2.1, S1.5, R1.1–R1.4, R2.2–R2.3, R3.1–R3.2, S2), answers worked by hand and checked to 3 significant figures |
| `test_api.py` | 367 | **Front-end ↔ back-end contract:** every URL in `index.html` exists, requests are sent exactly as the page sends them, responses are strict JSON (no `Infinity`/`NaN`), bad input returns a readable 400 |
| `stress_new_features.py` | 36 051 | Gas-law units, ionic/redox balancing, limiting reactant (see below) |
| `test_ui.py` | 102 | **Browser click-through** with Playwright: opens the real page in Chromium, clicks every module and option, presses "Try example" and Calculate, checks significant-figure rounding, Copy, Enter, the limiting → % yield chain, recent calculations, and theme/accent saving |

### Browser tests

```bash
py -m pip install -r requirements-dev.txt
py -m playwright install chromium
py test_files/test_ui.py
```

Without Playwright the suite prints how to install it and exits without failing.

### `stress_new_features.py`

Three kinds of check so a wrong value can't slip through:

- **Hand-worked answers** (textbook / IB values) — and each expected equation is itself checked for balance, so a typo in the test can't hide a bug
- **Independent checks** that don't reuse the code under test: closed-form combustion coefficients, atom + charge conservation counted separately, mass conservation, SI round-trips
- **Randomised property checks** with a fixed seed: every unit combination, shuffled species order, different charge notations, scaling amounts, grams vs moles

Each fix was also verified by deliberately breaking it: the suite fails when the balance check, ion table or half-equation method is removed.

---

## Design

- `check` / `ok` helpers compare numbers with a tolerance (or at 3 s.f. for IB answers); `check_raises` / `raises` verify error handling.
- Failures are listed again at the end of each run.
- The console is switched to UTF-8 so Δ, °, ₀ and ≈ print on Windows.
