# Draft Single Line

Three single-line SVG fonts for pen plotters and vector lettering. Each path follows the centre of a stroke, so the pen or digital brush sets the weight of the letter.

**[Download all three fonts, specimens and licence](https://github.com/jahnDOTkoutrios/draft-single-line-svg/releases/latest/download/Draft-Single-Line.zip)** · [Try SVG Font Outliner](https://outline.jahnkoutrios.ch/) · [Try the Draft plotter](https://jahndotkoutrios.github.io/draft-single-line-pages/)

## Use the fonts in SVG Font Outliner

1. Open [SVG Font Outliner](https://outline.jahnkoutrios.ch/). Under **Basics → Font**, select **Chesa Regular** or **Chesa Serif**. Both are built in.
2. To use **Draft Single Line Mono** or a downloaded Chesa file, unzip the collection and choose **Presets → UPLOAD FONT**. Select the font SVG from the table below. The preview changes even if the **Font** menu still shows the previous selection.
3. Replace `Hello` and `World` with your text. Under **Basics**, adjust **Size** and **Space**. Try **DOT** for a dotted line or **NIB** for a pen effect.
4. Choose **EXPORT SVG** to save your lettering as a vector drawing.

| Typeface | Font file | Character set |
| --- | --- | --- |
| Draft Single Line Mono | [Draft-Single-Line.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/draft-single-line-svg/main/Draft-Single-Line.svg) | 174 Unicode characters including space, plus 23 named alternates |
| Chesa Regular | [250609_Chesa_REGULAR.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/draft-single-line-svg/main/250609_Chesa_REGULAR.svg) | A–Z, a–z, numerals, selected accents and punctuation |
| Chesa Serif | [250609_Chesa_SERIF.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/draft-single-line-svg/main/250609_Chesa_SERIF.svg) | Same character set as Chesa Regular |

The font files store glyphs inside an SVG `<font>` element. They can look blank in an image viewer. To see or plot the letterforms directly, open either specimen below. Both contain ordinary vector paths.

## Chesa Regular and Chesa Serif

![Chesa Regular and Chesa Serif side by side at the same stroke width](chesa-specimen.svg)

The two Chesa files come directly from SVG Font Outliner ([Regular](https://github.com/jahnDOTkoutrios/svgfontoutliner/blob/main/250609_Chesa_REGULAR.svg) · [Serif](https://github.com/jahnDOTkoutrios/svgfontoutliner/blob/main/250609_Chesa_SERIF.svg)). They share the internal family name `250609_Chesa`. Use the filenames to tell them apart. In both files, the colon, semicolon and ellipsis have no drawn strokes.

## Draft Single Line Mono

![Draft Single Line Mono specimen showing the alphabet, figures, symbols and arrows](specimen.svg)

This is the original **Mono** drawing. The font uses 1,000 units per em and a default advance of 630 units. Five symbols have individual widths. If you draw the paths yourself, use a stroke with round caps and joins and turn off fill.

The named alternates include `a.ss04` and `g.ss06`. SVG Font Outliner uses the default forms and skips the globe symbol.

### Make a first plot

1. Unzip the download and open the [Draft plotter](https://jahndotkoutrios.github.io/draft-single-line-pages/).
2. Drop `Draft-Single-Line.svg` on the machine. You can also choose **Aa → typeface menu → Open SVG font…**.
3. Type a short line, such as `Draft 0123`, and choose **Draw**.

## Licence

**Draft Single Line Mono, Chesa Regular and Chesa Serif** are free for noncommercial projects under the [Draft Single Line Noncommercial Font Licence](LICENSE). You can share noncommercial artwork made with any of the three fonts. Commercial projects and distribution of modified font files require separate permission from [jahnDOTkoutrios](https://github.com/jahnDOTkoutrios).
