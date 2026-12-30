---
title: "Klass Type1FontMetrics"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Type1.Type1FontMetrics‑klass. Representerar Type1 Font‑metrik"
type: docs
weight: 1510
url: /sv/net/aspose.font.type1/type1fontmetrics/
---
## Type1FontMetrics class

Representerar Type1-typsnittsmått.

```csharp
public class Type1FontMetrics : FontMetrics
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Ascender](../../aspose.font.type1/type1fontmetrics/ascender/) { get; } | Hämtar ascender-värde. |
| [CapHeight](../../aspose.font.type1/type1fontmetrics/capheight/) { get; } | Hämtar värdet för kapitälshöjd. |
| override [Descender](../../aspose.font.type1/type1fontmetrics/descender/) { get; } | Hämtar descender-värde. |
| override [FontBBox](../../aspose.font.type1/type1fontmetrics/fontbbox/) { get; } | Hämtar FontBBox-värde. |
| override [FontMatrix](../../aspose.font.type1/type1fontmetrics/fontmatrix/) { get; } | Hämtar teckensnittets transformationsmatris. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Hämtar IsFixedPitch-värde. |
| [ItalicAngle](../../aspose.font.type1/type1fontmetrics/italicangle/) { get; } | Hämtar värdet för kursiv vinkel. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Hämtar LineGap-värde. |
| [StdHW](../../aspose.font.type1/type1fontmetrics/stdhw/) { get; } | Hämtar StdHW‑värdet. |
| [StdVW](../../aspose.font.type1/type1fontmetrics/stdvw/) { get; } | Hämtar StdVW‑värdet. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Hämtar TypoAscender-värde. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Hämtar TypoDescender-värde. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Hämtar TypoLineGap-värde. |
| [UnderlinePosition](../../aspose.font.type1/type1fontmetrics/underlineposition/) { get; } | Hämtar värdet för understrykningsposition. |
| [UnderlineThickness](../../aspose.font.type1/type1fontmetrics/underlinethickness/) { get; } | Hämtar värdet för understrykningstjocklek. |
| override [UnitsPerEM](../../aspose.font.type1/type1fontmetrics/unitsperem/) { get; set; } | Hämtar värdet för understryknings‑UnitsPerEM. |
| [Weight](../../aspose.font.type1/type1fontmetrics/weight/) { get; } | Hämtar vikt. |
| [XHeight](../../aspose.font.type1/type1fontmetrics/xheight/) { get; } | Hämtar XHeight‑värde. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Returnerar ascender för en specifik teckenstorlek. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Returnerar glyph BBox. Returnerar FontBBox om BBox inte var definierad för glyphen. Kan åsidosättas av specifika fontkodningsarvklasser. |
| override [GetGlyphWidth](../../aspose.font.type1/type1fontmetrics/getglyphwidth/)(GlyphId) | Returnerar glyph‑bredd. Kan åsidosättas av specifika teckenkodningsärvda klasser. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Returnerar kerningvärde för glyphparet. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Returnerar line gap för en specifik teckenstorlek. |
| override [MeasureString](../../aspose.font.type1/type1fontmetrics/measurestring/)(string, double) | Mäter strängen och returnerar strängbredd. |
| override [SetGlyphWidth](../../aspose.font.type1/type1fontmetrics/setglyphwidth/)(GlyphId, double) | Ställer in glyph‑bredd. Stöds för närvarande inte. |

### Se även

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


