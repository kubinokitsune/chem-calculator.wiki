# Casio fx-CG50 Python Port

The calculator cut down to run in the **Python app** of a Casio fx-CG50 (and the
fx-9750GIII / fx-9860GIII, which run the same MicroPython). Ten files, about
75 KB, all offline — no add-in, no unlocking, nothing but the cable Casio ships.

**Folder:** `modules/casio-fx-cg50/`

If you would rather have softkeys, an icon in the MENU screen and colour, see
the [[Casio-fx-CG50-Add-in]]; this port is the option that installs nothing.

---

## Installing it

1. Connect the calculator and choose **USB Flash**; it appears as a drive.
2. Copy **all ten `.py` files** into the **root** of that drive — the Python app
   only lists files in the root.
3. Eject, then **MENU → Python**, highlight `chem.py`, **F1 (RUN)**, then
   **F6 (RUN)**.

---

## The files

| File | Holds |
|---|---|
| `chem.py` | the topic menu; loads one topic at a time |
| `chemcore.py` | element masses, formula parsing, number formatting, every input prompt |
| `chemstoi.py` | moles, percent composition, empirical/molecular, solutions, limiting reactant, yield, atom economy |
| `chemgas.py` | ideal gas, combined gas, Graham, Dalton, ICE, Q vs K, Le Chatelier, Kc ↔ Kp |
| `chemaqua.py` | pH/pOH, strong and weak acids and bases, buffers, titration, salt pH, Ka/Kb |
| `chemener.py` | calorimetry, Hess, bond enthalpies, ΔHf, entropy, Gibbs, cells, Faraday, rate order, Arrhenius, half-life, integrated rate laws |
| `chemstruct.py` | electron configuration, oxidation numbers, ionic formulas |
| `chemtools.py` | isotopes and Ar, uncertainties, index of hydrogen deficiency |
| `chembal.py` | the equation balancer, in exact fractions with no external libraries |
| `chemptab.py` | the periodic table: 118 elements, group/period/block, bond type |

Storage is not the constraint — **RAM is**. `chem.py` imports one topic module
at a time for that reason; merging the files would run the app out of memory.

---

## Writing on a calculator keypad

- Menus take the number or letter shown, then **EXE**; `0` or blank goes back.
- Formulas are typed as written: `H2O`, `Ca(OH)2`, `CuSO4.5H2O`. Case matters
  (`Co` is cobalt, `CO` is carbon monoxide), but all-lowercase input such as
  `hno3` is understood too.
- Equations for the balancer: `H2 + O2 = H2O` (`=`, `->` and `>` all work).
- Answers come to 4 significant figures, switching to scientific notation only
  outside 1e-4 … 1e6, which is what the narrow screen reads best.

---

## Limits the calculator imposes

The Python app is MicroPython 1.9.4 with an ASCII console, so the port is
written to match: **no f-strings, no classes or generators, ASCII only**, and
nothing imported beyond `math`. A test enforces all of that (see below).

- Text is ASCII, so it prints `dH`, `dG` and `dm3` rather than the symbols.
- The balancer takes neutral formulas only — no charges, and no half-equation
  balancing.
- The calculator's own periodic table (the **Physium** add-in) cannot be read
  from Python, so `chemptab.py` carries its own data.

---

## Testing

```bash
py modules/chemistry-calculator/test_files/test_casio.py
```

**281 checks**, run in CI on every push: every menu path driven with scripted
keypresses, the IB worked answers, all 118 elements compared against the desktop
table, and the MicroPython constraints above enforced with Python's own
tokenizer rather than guessed at with regular expressions.
