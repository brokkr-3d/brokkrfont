# Brokkr Serif 3D – examples

Brokkr Serif 3D is a draft (version 0.1).

## Specimens
![Brokkr Serif 3D in all three weights](specimen-text.png)

| Picture | What it shows |
|---|---|
| [`specimen-text.png`](specimen-text.png) | Sample lines in all three weights (above) |
| [`specimen-glyphs-Light.png`](specimen-glyphs-Light.png), [`-Regular`](specimen-glyphs-Regular.png), [`-Bold`](specimen-glyphs-Bold.png) | Every character, one weight per picture |
| [`specimen-kerning.png`](specimen-kerning.png) | Kerned words: grey without kerning, black with it |
| [`specimen-from-ttf.png`](specimen-from-ttf.png) | Drawn from the font files themselves, kerning applied |

## Test prints
Three 175 × 115 mm plates, 2 mm thick, with the same nine lines of text printed three ways.

| Plate | The text | Files | Finished side |
|---|---|---|---|
| **Face-down, two colours** | 0.6 mm deep (3 layers) in a second colour, in the face that lies on the bed | `brokkr_serif_3d_test.3mf`, or `brokkr_serif_3d_test_base.stl` + `brokkr_serif_3d_test_text.stl` | [`testplate-preview.png`](testplate-preview.png) |
| **Embossed** | 0.4 mm (2 layers) high on top, 2.4 mm in all | `brokkr_serif_3d_test_embossed.stl` | [`testplate-embossed-preview.png`](testplate-embossed-preview.png) |
| **Debossed** | 0.4 mm (2 layers) deep in the top | `brokkr_serif_3d_test_debossed.stl` | [`testplate-debossed-preview.png`](testplate-debossed-preview.png) |

Print every plate as it lies. **The face-down text is mirrored in the files:** in the slicer, seen from
above, it reads backwards; on the finished face, seen from below, it reads the right way round. Don't mirror
it again. The embossed and debossed text is read from above and is not mirrored.

### What is on the plates (top to bottom)
1. Regular 8 mm · 2. Light 8 mm + Æ Ø Å æ ø å · 3. Bold 8 mm + kerning (AVATAR, P.F.T.)
4. Digits and crossings (`# +`) · 5. Look-alikes `lIl1| O0 S5 B8` and `& @ %`
6. Regular 6 mm with dots and punctuation (`i.j:;!?`) and crossings (`f t 4`)
7. Bold 5 mm · 8. Regular 4 mm (0.4 mm strokes = 1 line) · 9. Bold 3 mm (0.45 mm strokes) – the size limits

### Slicer settings
Use the [slicer settings](../slicer-settings.md): **Arachne**, minimum wall width **50 %**, transitioning
threshold angle **40°**, transition length 40 %, **0.42 mm** lines for the first layer and both walls, and
0.2 mm layers, the first layer too. The text depths are whole layers only at 0.2 mm. OrcaSlicer also needs
*First layer minimum wall width* 50 %.

### How to load them
- **Face-down, PrusaSlicer** (MMU3, XL, multi-tool): open `brokkr_serif_3d_test.3mf`, pick your printer and
  filaments, and apply the settings. The parts already have their extruders: base 1, text 2.
- **Face-down, Bambu Studio / OrcaSlicer** (AMS): import **both STLs in one go** and answer **Yes** to "load as
  a single object with multiple parts", which keeps them aligned. Set the text part to filament 2 and the base
  to filament 1, and keep the prime tower on. With the text three layers deep the print has four filament
  changes (layers 1–4).
- **Embossed:** open the STL. For letters in a second colour, add a filament change at **2.2 mm** (layer 11),
  where only the letters are left.
- **Debossed:** open the STL. For two colours, add a filament change at **1.8 mm** (layer 9). The top 0.4 mm
  around the letters then prints in the second colour, and the letters' floors show the first.
- A smooth PEI or glass plate gives the cleanest face-down face; a textured plate shows its texture on it.

### Checked in the slicer
These exact files, sliced in PrusaSlicer 2.9.6 with those settings:
- **Face-down**, sliced as a two-extruder print. In each of the three text layers no plate line lands inside
  the text, and at most 0.4 mm of text line (of about 5,800 mm) lands outside it. Every one of the 238 text
  parts gets text plastic in every layer, and no text colour prints above 0.6 mm.
- **Embossed:** in both letter layers (2.2 and 2.4 mm), 0.4 mm of about 5,800 mm of line lands outside the
  letters, and all 238 parts print.
- **Debossed:** in the two layers around the letters (1.8 and 2.0 mm), no line lands in the letters, and all
  111 counters (the plate left standing inside o, e, a, …) print.
- With the slicers' default settings the plates lose small dots and counters; that comparison is in the
  [slicer settings](../slicer-settings.md#the-test-plates).

### What to look at
- **Face-down:** does the text read the right way round? Is the text colour solid, with no base colour showing
  through, and the other way round?
- **Serifs:** in Light, are they single clean lines that stay apart from their neighbours?
- **Crossings and joins** in Bold (`# + t f 4 W w x & *`): any speck of base colour in the middle?
- **Dots** at 6, 4 and 3 mm (`i j : ; ! ?` and the periods): are they there on all three plates?
- **Counters:** are the small ones (e a g & @ in Bold, the rings of Å å) open on the face-down plate, and do
  they stand on the debossed one?
- **Embossed:** are the Light strokes (0.4 mm wide, 0.4 mm high) whole, with clean tops?
- **Debossed:** are the floors flat, and the walls clean, in the small sizes?
- **Kerned pairs** (AV, VA, TA, P.F.T.): is there still base colour between the letters?
- The smallest size you would still call readable, per weight and per plate.
