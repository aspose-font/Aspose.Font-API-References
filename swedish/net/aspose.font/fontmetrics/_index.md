---
title: "Klass FontMetrics"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.FontMetrics klass. Representerar Font-mått"
type: docs
weight: 360
url: /sv/net/aspose.font/fontmetrics/
---
## FontMetrics class

Representerar Font‑mått.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Hämtar Ascender‑värde. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Hämtar Descender‑värde. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | Hämtar FontBBox-värde. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | Hämtar FontMatrix‑värde. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Hämtar IsFixedPitch-värde. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Hämtar LineGap-värde. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Hämtar TypoAscender-värde. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Hämtar TypoDescender-värde. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Hämtar TypoLineGap-värde. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | Hämtar UnitsPerEM-värde. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Returnerar ascender för en specifik teckenstorlek. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Returnerar glyph BBox. Returnerar FontBBox om BBox inte var definierad för glyphen. Kan åsidosättas av specifika fontkodningsarvklasser. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Returnerar glyphbredd. Kan åsidosättas av specifika fontkodningsarvingar. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Returnerar kerningvärde för glyphparet. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Returnerar line gap för en specifik teckenstorlek. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Mäter strängen och returnerar strängbredd. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Ställer in glyfbredd. |

### Se även

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


