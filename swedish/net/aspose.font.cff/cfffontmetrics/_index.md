---
title: "Klass CffFontMetrics"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Cff.CffFontMetrics‑klass. Representerar CFF‑teckensnittsmått"
type: docs
weight: 40
url: /sv/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

Representerar CFF-typsnittsmått.

```csharp
public class CffFontMetrics : FontMetrics
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Hämtar Ascender‑värde. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Hämtar Descender‑värde. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | Hämtar FontBBox-värde. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | Hämtar FontMatrix‑värde. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Hämtar IsFixedPitch-värde. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Hämtar LineGap-värde. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Hämtar TypoAscender-värde. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Hämtar TypoDescender-värde. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Hämtar TypoLineGap-värde. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | Hämtar UnitsPerEM-värde. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Returnerar ascender för en specifik teckenstorlek. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Beräknar transformationsmatris för glyf specificerad med id. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Returnerar glyph BBox. Returnerar FontBBox om BBox inte var definierad för glyphen. Kan åsidosättas av specifika fontkodningsarvklasser. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Returnerar glyfbredd. Kan åsidosättas av specifika Font‑kodningsarvingar. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Returnerar kerningvärde för glyphparet. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Returnerar line gap för en specifik teckenstorlek. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Mäter strängen och returnerar strängbredd. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Ställer in glyfbredd. |

### Se även

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


