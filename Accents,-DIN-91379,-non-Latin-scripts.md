## A New Version is in work
A new version is in work, see https://github.com/LibrePDF/OpenPDF/pull/1519 and https://github.com/vk-github18/vk-public/blob/main/Accents,-DIN-91379,-non-Latin-scripts.md.

This is the description of the current version.

## Correct positioning of accents
To process text containing letters composed of multiple Unicode glyphs e.g. letters with accents,
it is necessary to compute the correct positioning of the glyphs and code this positions into the resulting
PDF file.

OpenPDF can process such texts starting with release 1.3.24.
This page describes the usage for release 3.0.0 and newer, for old releases see [Accents, DIN 91379, non Latin scripts (2025-06-06)](https://github.com/LibrePDF/OpenPDF/wiki/Accents,-DIN-91379,-non-Latin-scripts/5d4f967472cc1459cb484adfa86e4ad1db19b8cc).

Internally OpenPDF uses Java2D builtin routines for glyph layout, reordering and substitution. 
For Java 9 and newer these routines rely on the HarfBuzz shaping library.

## DIN 91379
We tested this approach with letters conforming to "DIN 91379: Characters and defined character sequences in Unicode for the electronic processing of names and data exchange in Europe, with CD-ROM" (and the predecessor DIN SPEC 91379) which describes a subset of Unicode consisting mainly of
Latin letters and diacritic signs. This standard is mandatory for the data exchange of the German administration with citizens and businesses since Nov. 2024.

## Non-Latin scripts
The processing of text in other languages and scripts using this approach should be possible, you are invited
to try it and share the results.

## Usage
### 1. Step: Enable advanced glyph layout
```
import org.openpdf.text.pdf.LayoutProcessor
...
    LayoutProcessor.enable();
```
Optionally you can enable kerning and ligatures.
```
    LayoutProcessor.setKerning();  
    LayoutProcessor.setLigatures();
```
You can also enable advanced glyph layout, kerning and ligatures in one step.
```
    LayoutProcessor.enableKernLiga(); 
```

LayoutProcessor is designed that `enable()`, `enableKernLiga()`, `setKerning()` and `setLigatures()` are called only once at the start.
It is not designed to be enabled, disabled and enabled again.


### 2. Step: Provide an OpenType font
Provide an OpenType font containing the necessary characters and positioning information, e.g.
a font from the [Google Noto fonts.](https://www.google.com/get/noto/)
If no OpenType font is provided, LayoutProcessor will do nothing.
```
    float fontSize = 12.0f;
    String fontDir = "org/openpdf/examples/fonts/";
    FontFactory.register(fontDir+"noto/NotoSans-Regular.ttf", "notoSans");
    Font notoSans = FontFactory.getFont("notoSans", BaseFont.IDENTITY_H, true, fontSize);
```
Java's <code>Bidi</code>-class is used to deduce the text direction for each chunk of text.
Optionally you can specify the text direction per font.
```
    Font notoSansArabic = getFont(fontDir+"noto/NotoSansArabic-Regular.ttf", "notoSansArabic", fontSize);
    LayoutProcessor.setRunDirectionRtl(notoSansArabic);

```

### 3. Step: Further processing 
Process the document or form as usual.

## Examples
### Producing a document
[GlyphLayoutDocumentDin91379.java](https://github.com/LibrePDF/OpenPDF/blob/master/pdf-toolbox/src/test/java/org/openpdf/examples/fonts/GlyphLayoutDocumentDin91379.java)

### Processing a form
[GlyphLayoutFormDin91379.java](https://github.com/LibrePDF/OpenPDF/blob/master/pdf-toolbox/src/test/java/org/openpdf/examples/fonts/GlyphLayoutFormDin91379.java)

### Producing a document with bidirectional text
[GlyphLayoutDocumentBidi.java](https://github.com/LibrePDF/OpenPDF/blob/master/pdf-toolbox/src/test/java/org/openpdf/examples/fonts/GlyphLayoutDocumentBidi.java)

### Specify direction per font
[GlyphLayoutDocumentBidiPerFont.java](https://github.com/LibrePDF/OpenPDF/blob/master/pdf-toolbox/src/test/java/org/openpdf/examples/fonts/GlyphLayoutDocumentBidiPerFont.java)

### Specify kerning and ligatures per font
[GlyphLayoutDocumentKernLigaPerFont.java](https://github.com/LibrePDF/OpenPDF/blob/master/pdf-toolbox/src/test/java/org/openpdf/examples/fonts/GlyphLayoutDocumentKernLigaPerFont.java)

## References
1. [DIN 91379 (English Wikipedia)](https://en.wikipedia.org/wiki/DIN_91379)
2. [DIN 91379 (German Wikipedia)](https://de.wikipedia.org/wiki/DIN_91379)
3. [DIN 91379 Characters and Sequences (GitHub)](https://github.com/String-Latin/DIN-91379-Characters-and-Sequences)
4. [DIN 91379:2022-08: Characters and defined character sequences in Unicode for the electronic processing of names and data exchange in Europe, with CD-ROM](https://www.beuth.de/de/norm/din-91379/353496133) (access chargeable)
5. [Decision of IT Planungsrat 2022/51](https://www.it-planungsrat.de/beschluss/beschluss-2022-51) (in German)
6. [Noto Arimo](https://github.com/notofonts/Arimo)
7. Noto Latin, Greek, Cyrillic fonts, see [Google](https://www.google.com/get/noto/), [GitHub](https://github.com/notofonts/latin-greek-cyrillic)
8. [HarfBuzz text shaping library](https://harfbuzz.github.io/)

