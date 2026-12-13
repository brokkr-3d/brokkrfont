# Slicer settings for Brokkr 3D text

For a 0.4 mm nozzle, and the same for all three ways of printing the text: face-down in a second colour,
embossed and debossed. The first three settings matter most; the [README](../README.md#slicer-settings) lists
only those.

- **Bambu Studio and OrcaSlicer:** *Process → Quality*, with *Advanced* switched on. OrcaSlicer calls *Initial
  layer* "First layer".
- **PrusaSlicer:** *Print Settings* in Expert mode – the perimeter generator in *Layers and perimeters*, the
  rest in *Advanced*.

## The settings
| | Setting: Bambu Studio / OrcaSlicer (PrusaSlicer) | Set to | Bambu default | Why? |
|---|---|---|---|---|
| 1 | **Wall generator** (Perimeter generator) | **Arachne** | Classic | Fits the line width to each stroke, so thin strokes, dots and crossings fill |
| 2 | **Minimum wall width** (Minimum perimeter width) | **50 %** | 85 % | Keeps the smallest dots and periods |
| 3 | **Wall transitioning threshold angle** (Perimeter transitioning threshold angle) | **40°** | 10° | Fills the middle of crossings and sharp joins |
| 4 | Wall transition length (Perimeter transition length) | 40 % | 100 % | Makes the change from one line count to the next shorter, to suit short strokes |
| 5 | Line width → Initial layer, Outer wall, Inner wall (Extrusion width → First layer, External perimeters, Perimeters) | 0.42 mm | 0.5 / 0.42 / 0.45 mm | One width for every text layer. It leaves the least background empty; wider lines lose the smallest dots |
| 6 | Layer height and Initial layer height (Layer height, First layer height) | 0.2 mm | 0.2 mm | Keeps the text depths whole layers: 3 face-down, 2 embossed or debossed |
| 7 | Elephant foot compensation | leave it | 0.15 mm | It did not change the text |
| | OrcaSlicer only: **First layer minimum wall width** | **50 %** | (Orca: 85 %) | Orca uses it instead of 2 in the first layer, where face-down text is |

Everything else stays as the printer profile has it.

## Which settings matter
| Setting | Matters? |
|---|---|
| Arachne | **Most of all** |
| Minimum wall width 50 % and transitioning threshold angle 40° | **Yes**, and as a pair |
| Transition length 40 % and 0.42 mm lines | A little |
| Elephant foot compensation | No |

These are the results of slicing in PrusaSlicer 2.9.6 (see [How the tests were run](#how-the-tests-were-run)).
Bambu Studio and OrcaSlicer are built on PrusaSlicer and have the same Arachne settings, but they were not
tested directly. "Uncovered" is text area with no plastic, added up over every glyph of one weight at 8 mm caps.

**Is Arachne enough? No.** It is the biggest single step, but on its own it still loses small dots.
- **Classic walls** (Bambu's default profile) leave the most text uncovered and fill Bold's strokes with gap
  fill. Serif Bold: 32 mm² with Classic, 3.0 mm² with Arachne alone, 1.2 mm² with the whole list. On the test
  plates Classic loses 6–7 dots, among them the dot of the Light i at 8 mm (Serif) and a Bold 5 mm dot (Sans).
- **Arachne on its own** still leaves holes where strokes cross and in the middle of dots (Serif Regular:
  6.3 mm² with 0.4 mm lines). On the plates it loses small parts: 2 dots on the Serif face-down plate, 4 on the
  embossed one and 6 on the Sans plate, all at 3–4 mm caps. On the debossed plate it loses the counter of the
  3 mm g and the ring hole of the 6 mm å.
- **Minimum wall width 50 %** keeps the small dots: with it added to Arachne, the face-down and embossed
  plates lose none. The debossed plate still loses the eyes of two 3 mm Bold e's until 40° is set as well.
- **Transitioning threshold angle 40°** fills crossings and sharp joins (Bold `W w 4 f t # X + z` gain the
  most). On its own it loses more: 6 dots on the Serif face-down and embossed plates and on the Sans plate,
  and the ring hole of the 6 mm å on the debossed one. With 50 % and 40° together, no Serif plate loses
  anything.
- **Transition length 40 %** changes little. On its own it does nothing useful. With 50 % and 40° it helps the
  Serif's Light and both Regulars a little and makes the Sans's Bold a little worse.
- **Line width:** from 0.4 to 0.5 mm the small specks just move around, and wider lines cover Bold best
  (Serif Bold: 0.05 mm² at 0.5 mm). 0.42 leaves the least background empty, and only 0.4 and 0.42 lose
  nothing on the plates. Bambu's 0.5 mm first layer and 0.45 mm inner wall lose the two smallest Sans dots
  (0.45 mm, 3 mm caps).
- **Elephant foot compensation 0.15 mm** left the text alone. PrusaSlicer pulled in the plate's outer edge by
  0.15 mm and nothing else.

## The numbers
### Every glyph on its own
The first layer, with every glyph sliced on its own at 8 mm caps, in mm² added up over all glyphs of a weight
(Light / Regular / Bold). *Text* is text left uncovered; *background* is plate colour left empty next to the
text. The width is the first layer's line width.

| Settings | Serif text | Sans text | Serif background | Sans background |
|---|---|---|---|---|
| Classic walls, 0.5 mm (Bambu's default profile) | 6.17 / 4.85 / 31.73 | 2.63 / 8.69 / 12.29 | 7.09 / 8.55 / 11.54 | 3.80 / 4.15 / 3.13 |
| Arachne only, 0.5 mm | 2.32 / 0.89 / 3.05 | 0.52 / 2.04 / 5.19 | 5.00 / 5.62 / 6.85 | 3.47 / 2.37 / 1.85 |
| Arachne only, 0.4 mm | 2.33 / 6.33 / 3.06 | 0.50 / 6.17 / 4.75 | 4.58 / 5.88 / 6.74 | 2.18 / 0.80 / 3.11 |
| Arachne + 50 %, 0.4 mm | 0.87 / 0.67 / 2.70 | 0.26 / 1.78 / 4.26 | 4.66 / 5.25 / 5.40 | 1.99 / 0.64 / 2.23 |
| Arachne + 40°, 0.4 mm | 0.95 / 1.99 / 1.34 | 0.59 / 2.35 / 3.59 | 3.17 / 3.89 / 3.86 | 1.47 / 0.70 / 2.25 |
| Arachne + transition length 40 %, 0.4 mm | 2.33 / 7.64 / 3.23 | 0.49 / 6.70 / 4.58 | 4.57 / 5.75 / 6.97 | 2.19 / 0.78 / 3.26 |
| Arachne + 50 % + 40°, 0.4 mm | 0.96 / 0.58 / 2.25 | 0.30 / 0.47 / 3.22 | 3.25 / 3.37 / 3.92 | 1.15 / 0.61 / 1.44 |
| Arachne + all three, 0.4 mm | 0.32 / 0.10 / 2.16 | 0.32 / 0.27 / 3.90 | 3.22 / 3.36 / 3.94 | 1.16 / 0.58 / 1.36 |
| **Arachne + all three, 0.42 mm** | **0.27 / 0.83 / 1.17** | **0.28 / 0.18 / 1.51** | **1.57 / 1.08 / 0.94** | **0.71 / 0.26 / 0.38** |
| Arachne + all three, 0.45 mm | 0.37 / 0.66 / 0.31 | 0.27 / 0.70 / 1.27 | 1.77 / 1.46 / 1.01 | 0.94 / 0.42 / 0.38 |
| Arachne + all three, 0.5 mm | 0.60 / 0.71 / 0.05 | 0.27 / 0.79 / 0.65 | 2.92 / 2.40 / 1.55 | 1.38 / 0.66 / 0.72 |

Only Classic made gap fill: 1,589 mm in the Serif's Bold and 1,416 mm in the Sans's.

### The test plates
The [example plates](.) sliced whole. The table counts text parts with no plastic in the worst text layer: out
of 238 on the Serif plates and 236 on the Sans plate. For the debossed plate it counts counters, out of 111.

| Settings | Serif face-down | Serif embossed | Serif debossed | Sans face-down |
|---|---|---|---|---|
| **The list above (0.42 mm lines)** | **0** | **0** | **0** | **0** |
| The list, 0.4 mm lines | 0 | 0 | 0 | 0 |
| The list, inner wall 0.45 mm | 0 | 0 | 0 | 2 (layers 2–3) |
| The list, Bambu's default widths (0.5 / 0.42 / 0.45 mm) | 0 | 0 | 0 | 2 |
| Arachne + 50 % + 40°, default widths | 0 | 0 | 0 | 2 |
| Arachne + 50 % only, default widths | 0 | 0 | 2 | 2 |
| Arachne + 40° only, default widths | 6 | 6 | 1 | 6 |
| Arachne only, default widths | 2 | 4 | 2 | 6 |
| Classic walls, Bambu's default profile | 7 | 6 | 1 | 7 |

On the face-down plates none of the plate's line landed in the text in any run. With Arachne, at most 0.4 mm of
the text's line per layer landed outside the letters, out of 4,000–6,100 mm; with Classic, up to 3.2 mm.

## How the tests were run
- **Every glyph on its own:** each weight sliced at 8 mm caps as a one-layer plate, twice: the glyphs as text,
  and a background plate with the glyphs cut out. Each glyph's toolpaths were painted into a 0.03 mm raster and
  compared with its outline. *Uncovered text* is glyph area that no text line covers; *background left empty* is
  plate colour missing within 0.8 mm of a glyph.
- **The test plates:** the face-down plates sliced as a two-extruder print, the embossed and debossed plates with
  one extruder, and every layer the text is in checked: text parts with no plastic, counters on the debossed
  plate, and line that lands in the wrong colour.
- In all, 28 runs over every glyph (14 setting variants for each family) and 47 slicings of whole plates.
