# Brokkr 3D fonts

Monoline fonts made for **3D printing**: text printed in a second colour in the **first layer** of a print, or
embossed and debossed on top. Every stroke is a whole number of 0.4 mm nozzle lines at the base size (8 mm cap
height), stroke ends and junctions are rounded, and gaps never get narrower than a line, so the text prints
clean in both colours.

| Family | Fonts | Version | Examples |
|---|---|---|---|
| **Brokkr Sans 3D** | [`fonts/BrokkrSans3D/`](fonts/BrokkrSans3D/) – Light, Regular, Bold | 0.9 | [Specimens and a test print](examples/sans/) |
| **Brokkr Serif 3D** | [`fonts/BrokkrSerif3D/`](fonts/BrokkrSerif3D/) – Light, Regular, Bold | 0.1, draft | [Specimens and three test prints](examples/serif/) |

![Brokkr Sans 3D specimen](examples/sans/specimen-text.png)

![Brokkr Serif 3D specimen](examples/serif/specimen-text.png)

## At a glance
- 101 characters: A–Z, a–z, Æ Ø Å æ ø å, 0–9 and all printable ASCII punctuation.
- Strokes at **8 mm caps**: Light 0.4 mm (1 line) · Regular 0.8 mm (2 lines) · Bold 1.2 mm (3 lines).
  Caps are 0.7 em, so if your tool's size is the em size, size 11.43 mm gives 8 mm caps (tools differ — check).
- Kerned (about 950–1,500 pairs per weight), with a printing floor: letters never come closer than the stroke
  width plus 30 units, so the background colour still prints between them. Digits are not kerned.
- The test prints are checked in the slicer but not yet printed.

## Slicer settings
These three settings matter most for the text (0.4 mm nozzle):

| Setting | Set to | Why? |
|---|---|---|
| **Wall generator** | **Arachne** | It fits the line width to each stroke. Bambu Studio's default, *Classic*, leaves far more of the text uncovered and drops small dots – in the tests even the dot of an 8 mm Light i. |
| **Minimum wall width** | **50 %** | It keeps the smallest dots and periods. At the default 85 %, Arachne skips some of them in 3–4 mm text. |
| **Wall transitioning threshold angle** | **40°** | It fills the middle of crossings and sharp joins (W, X, 4, +). At the default 10°, small holes stay there. |

- **Bambu Studio and OrcaSlicer:** *Process → Quality*, with *Advanced* switched on. OrcaSlicer also has
  *First layer minimum wall width*: set it to 50 % too.
- **PrusaSlicer** (Expert mode): *Print Settings → Layers and perimeters → Perimeter generator*. The other two
  are under *Advanced*: *Minimum perimeter width* and *Perimeter transitioning threshold angle*.

Arachne alone is not enough: in the tests it still dropped small dots and left holes in crossings until the
other two were set as well. The full list (line widths, layer height and more), what each setting does and the
slicer tests behind it are in **[examples/slicer-settings.md](examples/slicer-settings.md)**.

Text on the bed side is seen from below, so it has to be **mirrored left–right in the model** to read the right
way round (the face-down test plates already are). Embossed or debossed text on top is not mirrored.

## Licence
Copyright 2026 **Brokkr 3D AS** (https://brokkr.design).

- **The fonts** (`fonts/`): [SIL Open Font License 1.1](OFL.txt) with the **Reserved Font Name "Brokkr"**. You
  may use, study, modify and share them, and bundle them with software — but not sell the fonts on their own,
  and modified versions must stay under the OFL and may not use the name "Brokkr" (rename them). Covers Brokkr
  Sans 3D, Brokkr Serif 3D and future Brokkr families.
- **What you make with the fonts** — prints, STL/3MF files, labels, products — is yours and not restricted by
  the licence.

Contributions are welcome under the same licence. Outside contributions to the fonts may be asked to sign a
contributor agreement, so Brokkr 3D AS keeps the option of offering other licence terms later.
