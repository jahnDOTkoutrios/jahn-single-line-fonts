# Jahn Single Line Fonts

Draft Single Line Mono, Draft Single Line Proportional, Chesa Regular and Chesa Serif are SVG fonts for pen plotters and vector lettering. Each path follows the centre of a stroke, so the pen or digital brush sets the weight of the letter.

> **Work in progress**
>
> All four fonts have incomplete character sets. Check your text for missing letters, accents, punctuation and symbols before you plot or export it.

**[Download the four fonts](https://github.com/jahnDOTkoutrios/jahn-single-line-fonts/releases/latest/download/Draft-Single-Line.zip)** · [Get all seven PNGs](https://github.com/jahnDOTkoutrios/jahn-single-line-fonts/releases/latest/download/Jahn-Single-Line-Gallery.zip) · [Try the plotter](https://jahndotkoutrios.github.io/draft-single-line-pages/) · [Open Outliner](https://outline.jahnkoutrios.ch/) · [Licence](LICENSE)

![Draft Single Line Mono on a grid of tiles with six larger tiles spelling Draft in the centre](gallery/draft-six-impressions.webp)

*Draft, from Six Impressions.* Read the six centre tiles from left to right to see ink on paper, embroidery, filament, milled aluminium, gel and laser light.

## Plotted examples

These Blender renders use the same SVG paths as the font downloads. A broad marker draws the coloured numerals before a fine black pen adds the lettering.

| Chesa Regular | Chesa Serif |
| --- | --- |
| ![Chesa Regular over a blue 12 and a red 3](gallery/chesa-regular.webp) | ![Chesa Serif over a red 45 and a pink 6](gallery/chesa-serif.webp) |
| **Draft Single Line Mono** | **Draft Single Line Proportional** |
| ![Draft Mono over a teal 78 and a violet 9](gallery/draft-mono.webp) | ![Draft Proportional over a violet 01 and a gold 2](gallery/draft-proportional.webp) |

## Try the Draft plotter

1. Unzip the download and open the [Draft plotter](https://jahndotkoutrios.github.io/draft-single-line-pages/).
2. Drop any one of the four **font SVGs** listed below onto the machine. You can also choose **Aa → typeface menu → Open SVG font…**.
3. Type `Chesa 12` or your own text and choose **Draw**. To compare fonts, choose **Clear**, drop another font and draw again.

Chesa Regular and Serif both appear as `250609_Chesa` in the plotter. Choose the file ending in `_REGULAR.svg` or `_SERIF.svg`. Look at the two ends of the capital **C** to see the difference.

## Use the fonts in SVG Font Outliner

1. Open [SVG Font Outliner](https://outline.jahnkoutrios.ch/). Under **Basics → Font**, select **Chesa Regular** or **Chesa Serif**. Both are built in.
2. To use either **Draft** font or a downloaded Chesa file, unzip the collection and choose **Presets → UPLOAD FONT**. Select the font SVG from the table below. The preview changes even if the **Font** menu still shows the previous selection.
3. Replace `Hello` and `World` with your text. Under **Basics**, adjust **Size** and **Space**. Try **DOT** for a dotted line or **NIB** for a pen effect.
4. Choose **EXPORT SVG** to save your lettering as a vector drawing.

## Font files

| Typeface | Font file | Character set |
| --- | --- | --- |
| Draft Single Line Mono | [Draft-Single-Line.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/jahn-single-line-fonts/main/Draft-Single-Line.svg) | 174 Unicode characters including space, plus 23 named alternates |
| Draft Single Line Proportional Original | [Draft-Single-Line-Proportional-Original.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/jahn-single-line-fonts/main/Draft-Single-Line-Proportional-Original.svg) | 174 Unicode characters including space |
| Chesa Regular | [250609_Chesa_REGULAR.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/jahn-single-line-fonts/main/250609_Chesa_REGULAR.svg) | A–Z, a–z, numerals, selected accents and punctuation |
| Chesa Serif | [250609_Chesa_SERIF.svg](https://raw.githubusercontent.com/jahnDOTkoutrios/jahn-single-line-fonts/main/250609_Chesa_SERIF.svg) | Same character set as Chesa Regular |

The font files store glyphs inside an SVG `<font>` element. They can look blank in an image viewer. To see or plot the letterforms directly, open any of the specimens below. Each contains ordinary vector paths.

## Draft Single Line Proportional and Mono

![Minimum WiFi 11 drawn in Mono and Proportional Original at the same size and stroke width](spacing.svg)

**Proportional Original** keeps the pen width constant and gives each character its own space. The `i` takes 238 units and the `W` takes 898. In **Mono**, both take 630 units.

To compare the two in the [Draft plotter](https://jahndotkoutrios.github.io/draft-single-line-pages/), type `Minimum WiFi 11`, open **Aa** and select **Text → Original** for proportional spacing or **Mono → Original** for fixed spacing.

## Chesa Regular and Chesa Serif

![Chesa Regular and Chesa Serif side by side at the same stroke width](chesa-specimen.svg)

The Chesa glyphs come from SVG Font Outliner ([Regular](https://github.com/jahnDOTkoutrios/svgfontoutliner/blob/main/250609_Chesa_REGULAR.svg) · [Serif](https://github.com/jahnDOTkoutrios/svgfontoutliner/blob/main/250609_Chesa_SERIF.svg)). In both files, the colon, semicolon and ellipsis have no drawn strokes.

### Chesa Regular

![Chesa Regular character tiles with a red gel C, milled h and a cobalt embroidered e](gallery/chesa-regular-six-impressions.webp)

The red gel C catches the light against a frosted tile. A ball mill cuts the h into aluminium, and blue thread forms the e.

### Chesa Serif

![Chesa Serif character tiles with a glowing yellow C, blue gel h and red embroidered e](gallery/chesa-serif-six-impressions.webp)

Here the laser lights up the C, blue gel traces the h, and red thread picks out the serifs on the e. Each Chesa board includes all 81 characters with drawn strokes.

## Draft Single Line Mono

![Draft Single Line Mono specimen showing the alphabet, figures, symbols and arrows](specimen.svg)

This is the original **Mono** drawing. The font uses 1,000 units per em and a default advance of 630 units. Five symbols have individual widths. If you draw the paths yourself, use a stroke with round caps and joins and turn off fill.

The named alternates include `a.ss04` and `g.ss06`. SVG Font Outliner uses the default forms and skips the globe symbol.

## Licence

All four fonts are covered by the [Draft Single Line Noncommercial Font Licence 2.0](LICENSE).

- **Noncommercial projects** are free. You can share the finished work without crediting each piece.
- **NGOs and people working on their behalf** can use the fonts free for public-benefit projects, including awareness campaigns, advocacy and donation appeals.
- **Military use and use for right-wing politics are prohibited**, including for NGOs and noncommercial projects. The [full terms](LICENSE) describe these restrictions.

Commercial use, including paid client work and products for sale, requires prior written permission. Sharing modified font files also requires separate permission. Contact [jahnDOTkoutrios](https://github.com/jahnDOTkoutrios).

Licence 2.0 applies to this collection starting with [release v2.0.0](https://github.com/jahnDOTkoutrios/jahn-single-line-fonts/releases/tag/v2.0.0). Earlier releases include their own licence terms.
