# Casio fx-CG50 Add-in (ChemCalc)

The calculator as a **native fx-CG50 application**: its own icon in the MENU
screen next to Statistics and Financial, F1–F6 softkeys, arrow-key navigation
and colour. It starts instantly, works offline, and needs nothing installed on
the calculator beyond one file.

**Folder:** `modules/casio-addin/` · **Built file:** `ChemCalc.g3a` (about 136 KB)

---

## Installing it

1. Connect the calculator with its USB cable and choose **USB Flash** on the
   calculator's screen. It appears as a removable drive.
2. Copy **`ChemCalc.g3a`** into the **root** of that drive.
3. Eject the drive. ChemCalc is now in the **MENU** screen.

To update it later, delete the old file first and copy the new one over.

---

## Why a native add-in rather than Python

The fx-CG50's Python app has **no way to read a keypress**: `input()` is all it
offers. Softkeys, arrow-key menus and a MENU icon are therefore impossible from
a `.py` file — Casio only added `getkey()` on the newer fx-CG100, and never
backported it. Anything that behaves like the calculator's own applications has
to be a native add-in written in C.

The [[Casio-fx-CG50-Python-Port]] exists for people who would rather not install
an add-in; it does the same chemistry through the Python app's console.

---

## Using it

| Key | What it does |
|---|---|
| Arrows | move through a menu or scroll a result |
| EXE | choose, accept an entry, leave a result page |
| EXIT | go back one level; at the topic list it leaves the add-in |
| number keys | jump straight to that menu entry |
| F1–F6 | whatever the labels along the bottom say |

**Typing a formula.** The keypad's own printed letters are used, so `C` is the
`ln` key and `O` is `9`. **ALPHA** (or F5) switches the field between letters
and digits, **SHIFT** (or F4) between capitals and small letters, and F1–F3 put
in `(`, `)` and the hydrate dot. The mode is shown in the top right corner.

**Typing a number.** `(-)` makes it negative and `EXP` starts a power of ten, so
`1.74` `EXP` `(-)` `5` is 1.74 × 10⁻⁵. Where a screen says *blank to skip*,
pressing EXE on the empty field moves on.

**Examples everywhere.** Each menu shows a worked example for whatever is
highlighted, and each procedure shows one while it asks its questions — so what
to type is on the screen rather than in your memory. The examples are real
answers taken from the test suite, which makes them a way to check the
calculator as well:

> `CaCO3, 10 g -> 0.0999 mol`
> `Ka 1.74e-5, c 0.1 -> pH 2.88 (ethanoic)`
> `Fe, or iron, or 26 - all find iron`

---

## What it covers

| Topic | Screens |
|---|---|
| **Stoichiometry** | moles ↔ mass ↔ particles ↔ volume at STP, percent composition, empirical and molecular formula, percentage yield, atom economy |
| **Gases and equilibrium** | pV = nRT, the combined gas law, Graham's law, Kc ↔ Kp, an ICE table solved by bisection |
| **Acids and bases** | pH/pOH/[H⁺]/[OH⁻], strong and weak acids and bases, buffers, Ka/Kb/pKa/pKb |
| **Energy, cells, rates** | calorimetry, bond enthalpies, ΔG = ΔH − TΔS, ΔG = −RT ln K, cell potential, electrolysis, Arrhenius, half-life |
| **Equation balancer** | any ordinary equation, in exact whole numbers |
| **Periodic table** | all 118 elements, group and period listings, bond type from electronegativity |
| **Structure and data** | electron configuration (with the Cr/Cu exceptions), oxidation numbers, ionic formulas, isotopes and Ar, uncertainties, index of hydrogen deficiency |

Data-booklet values throughout: R = 8.31 J K⁻¹ mol⁻¹, molar volume 22.7 dm³ mol⁻¹
at STP, F = 96500 C mol⁻¹, Kw = 1.00 × 10⁻¹⁴, c(water) = 4.18 J g⁻¹ K⁻¹, answers
to 4 significant figures.

### What it does not do

- No structural drawing, reaction prediction or spectra.
- The balancer takes neutral formulas only: no charges and no half-equation
  (acidic/basic medium) balancing, both of which the desktop version does.
- Element data covers mass and electronegativity, not ionisation energies,
  radii or melting points.

---

## How it is built

```
src/core/      the chemistry: plain C99, no calculator headers at all
src/ui/        title bar, softkeys, menus, entry fields, result pages
src/screens/   one file per topic, built from the two above
test/          tests that run on a PC
assets-cg/     the MENU icons (and the script that draws them)
```

`src/core` never includes a calculator header, so **the same files compile for
the add-in and for the tests**. That is what allows the chemistry to be checked
without a calculator in the loop.

Building needs the [fxSDK and gint](https://git.planet-casio.com/Lephenixnoir/fxsdk),
which run on Linux (WSL works on Windows):

```bash
sudo apt install git build-essential cmake pkg-config python3 python3-pil \
    libpng-dev libusb-1.0-0-dev libudisks2-dev libncurses-dev libsdl2-dev
git clone https://git.planet-casio.com/Lephenixnoir/GiteaPC.git
cd GiteaPC && make install
giteapc install Lephenixnoir/fxsdk Lephenixnoir/sh-elf-gcc Lephenixnoir/gint

cd modules/casio-addin && fxsdk build-cg      # produces ChemCalc.g3a
```

`python3-pil` is not optional: gint converts its fonts with it and the build
fails late without it.

---

## Testing

```bash
make -C test          # both suites
make -C test core     # the chemistry only
make -C test screens  # the menus and screens
```

**349 checks** — 305 for the chemistry and 44 for the screens — run in CI on
every push. The expected values are the same hand-worked IB figures the desktop
calculator and the Python port are tested against, so the three versions cannot
quietly disagree with one another.

The screens are tested as well as the sums. `test/fake_gint.c` stands in for the
calculator's screen and keypad: it records everything drawn and hands out
keypresses the test queued beforehand, working out the ALPHA and SHIFT presses
needed to type something like `CaCO3`. The tests therefore drive the **real**
menus and entry fields, and read back what a student would see.

Two habits carried over from the rest of the project:

- The balancer's answers are checked by counting the atoms on both sides
  independently, not by comparing with a stored answer — a wrong result cannot
  pass by agreeing with the arithmetic that produced it.
- `chem_format` works its digits out with whole-number arithmetic instead of
  asking the C library for `%f`. The library on the calculator is not the one
  the tests run against, so this makes the tested code and the running code the
  same code. Twenty-five edge cases and 10 000 random values guard it.

---

## Things that went wrong, and what they were

Worth recording, because none of them could be found on a PC:

| Symptom | Cause |
|---|---|
| The icon appeared but the add-in never started | `generate_g3a` leaves the **internal name** empty; the OS makes a main-memory directory from it at launch, and without one the launch fails |
| It opened once, then only after some other app had been opened | An add-in that returns from `main()` is *resumed* by the OS, and then exits again immediately. `gint_setrestart(1)` makes gint jump back to the entry point instead |
| Checksums rejected after setting the internal name | `fxgxa --edit` rewrites the header without recalculating them; `fxgxa --repair` has to follow |
