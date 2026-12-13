# Brokkr Sans 3D – examples

## Specimens
![Brokkr Sans 3D in all three weights](specimen-text.png)

| Picture | What it shows |
|---|---|
| [`specimen-text.png`](specimen-text.png) | Sample lines in all three weights (above) |
| [`specimen-glyphs-Light.png`](specimen-glyphs-Light.png), [`-Regular`](specimen-glyphs-Regular.png), [`-Bold`](specimen-glyphs-Bold.png) | Every character, one weight per picture |
| [`specimen-kerning.png`](specimen-kerning.png) | Kerned words: grey without kerning, black with it |
| [`specimen-from-ttf.png`](specimen-from-ttf.png) | Drawn from the font files themselves, kerning applied |

## Test print
A 144 × 114 × 2 mm plate with the text **0.6 mm deep (3 layers)** in a second colour, on the face that touches
the bed. Print it as it lies, text side down. **The text is mirrored in the files:** in the slicer, seen from
above, it reads backwards; on the finished face, seen from below, it reads the right way round. Don't mirror it
again. [`testplate-preview.png`](testplate-preview.png) shows the finished face.

| File | Use |
|---|---|
| `brokkr_sans_3d_test.3mf` | PrusaSlicer project: one object, **base = extruder 1, text = extruder 2** already assigned |
| `brokkr_sans_3d_test_base.stl` + `brokkr_sans_3d_test_text.stl` | Same parts for any slicer (they share one coordinate system) |

### What is on the plate (top to bottom)
1. Regular 8 mm · 2. Light 8 mm + Æ Ø Å æ ø å · 3. Bold 8 mm + kerning (AVATAR, P.F.T.)
4. Digits and crossings (`# +`) · 5. Look-alikes `lIl1| O0 S5 B8` and `& @ %`
6. Regular 6 mm with dots and punctuation (`i.j:;!?`) and crossings (`f t 4`)
7. Bold 5 mm · 8. Regular 4 mm (0.4 mm strokes = 1 line) · 9. Bold 3 mm (0.45 mm strokes) — the size limits

### Slicer settings
Use the [slicer settings](../slicer-settings.md): **Arachne**, minimum wall width **50 %**, transitioning
threshold angle **40°**, transition length 40 %, **0.42 mm** lines for the first layer and both walls, and
0.2 mm layers, the first layer too. OrcaSlicer also needs *First layer minimum wall width* 50 %; Bambu Studio
has no such setting.

### How to load it
- **PrusaSlicer (MMU3, XL, multi-tool):** open `brokkr_sans_3d_test.3mf`, pick your printer and filaments, and
  apply the settings. The parts already have their extruders.
- **Bambu Studio / OrcaSlicer (AMS):** import **both STLs in one go** and answer **Yes** to "load as a single
  object with multiple parts" (keeps them aligned). Then set the text part to filament 2, the base to filament 1.
  Keep the prime tower on.
- With the text three layers deep the print has four filament changes (layers 1–4) instead of two.
- A smooth PEI or glass plate gives the cleanest face; a textured plate shows its texture on the face.

### Checked in the slicer
Sliced as a two-extruder print in PrusaSlicer 2.9.6 with those settings, every one of the 236 text parts gets
text plastic in all three layers. No plate line lands in the text, no text line lands outside it, and no text
colour prints above 0.6 mm. With the slicers' default settings the plate loses small dots in the smallest rows;
that comparison is in the [slicer settings](../slicer-settings.md#the-test-plates).

### What to look at
- Does the text read the right way round on the face?
- Do the **dots** survive at 6, 4 and 3 mm (`i j : ; ! ?` and the periods)?
- **Crossings** in `# + t f 4`: any speck of base colour in the middle (expected only in Bold, small)?
- **Kerned pairs** (AV, VA, TA, P.F.T.): is there still base colour between the letters?
- **Light** 8 mm: are the strokes continuous single lines? **Bold**: are the small counters (e, a, &, @) open?
- Æ Ø Å æ ø å: rings and slash clean, ring holes open?
- Is the text colour solid, or does the base colour show through it (and the other way round)?
- Colour bleed at edges, and the smallest size you would still call readable, per weight.
