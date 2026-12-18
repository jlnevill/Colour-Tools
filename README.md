# Colour Tools

Self-contained browser tools for visualising camera chromaticity, colour space gamuts and luminance-aware gamut mapping.

**Live site:** https://jlnevill.github.io/Colour-Tools/

Each tool is a single HTML file. You don't need a server, an install or a network connection: download the file and open it in any modern browser.

## Tools

| Tool | File | Guide |
|---|---|---|
| Camera Chromaticity & Gamut Mapping (v5) | [`Color_Mapping_v5.html`](Color_Mapping_v5.html) | [PDF, 14 pages](Camera_Chromaticity_Gamut_Mapping_Guide_2.pdf) |
| Colour Space Gamut Mapping (v2) | [`Colorspace_Mapping_v2.html`](Colorspace_Mapping_v2.html) | [PDF, 19 pages](Colorspace_Gamut_Mapping_Guide.pdf) |
| Luminance-Aware Gamut Mapping (v4) | [`Luminance_Mapping_v4.html`](Luminance_Mapping_v4.html) | — |

### Camera Chromaticity & Gamut Mapping

Visualises the colour gamuts of professional digital cameras and compares them against industry-standard target colour spaces.

- Two plot types: a traditional CIE 1931 xy diagram and an xy polar plot centred on the working white point.
- Camera characteristics are derived from DNG ForwardMatrix 2 values extracted with ExifTool.
- Includes a separate X2DII camera matrix, X2DII CM1, derived directly from the embedded colour matrix of the .3fr file.

### Colour Space Gamut Mapping

Visualises industry-standard colour spaces on the CIE 1931 xy chromaticity diagram and polar plot, and shows how colours are transformed when converting from one colour space to another.

Five gamut-mapping strategies:

- **Compress:** scales the source gamut uniformly to fit.
- **Relative Colorimetric:** translates to the target white point, then clips.
- **Hard Clip:** keeps the intersection of source and target.
- **Hue-Preserve:** clips while holding hue constant.
- **Chroma Map:** scales chroma towards the interior.

### Luminance-Aware Gamut Mapping

A companion to the xy tools that adds the luminance dimension a chromaticity diagram leaves out.

- Covers 17 colour spaces with D50, D65 and D60 native white points.
- Derives the full RGB→XYZ matrix from each space's primaries and white point, and extracts the Y luminance coefficients that show each channel's contribution to brightness (for sRGB: 0.2126 / 0.7152 / 0.0722).
- Converts primaries and gamut boundaries to CIELAB and shows them in four views:
  - **a\*b\* plane:** hue and chroma.
  - **L\*C\* plane:** lightness against saturation. The C\* axis extends to 360 to fit ProPhoto's extreme primaries.
  - **L\*h° polar:** hue angle with L\* as the radius.
  - **3D LCh:** an interactive view of the source gamut (solid wireframe), the target (dashed wireframe) and the mapped gamut (shaded, colour-filled solid). Rotate it by dragging and zoom it from 30% to 200%.
- Each mapping strategy produces a distinct Lab shape. Compress shows a uniformly scaled source boundary. Relative Colorimetric shows the white-point-translated and clipped boundary. Hard Clip and Hue-Preserve show the source∩target intersection. Chroma Map shows a 50% chroma contour.
- The analysis panel reports Y coefficients, per-primary CIELAB values with ΔL\* impact ratings, and a narrative covering luminance weighting, per-channel lightness, mapping outcomes and a grey-balance verdict. You can export it as a plain-text report.

## Using the tools

- **Online:** open the [live site](https://jlnevill.github.io/Colour-Tools/) and pick a tool.
- **Offline:** download the `.html` file you want and open it in a browser. Nothing is sent anywhere.

## Licence

[GNU General Public License v3.0](LICENSE).

All tools are offered "as-is". I hope you find them useful!

— John L. Nevill
