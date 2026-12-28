---
title: "Klass TtfFontMetrics"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Ttf.TtfFontMetrics-klass. Representerar TTF Font-mått"
type: docs
weight: 920
url: /sv/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

Representerar TTF-typsnittsmetrik.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Hämtar ascender-värde. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Hämtar descender-värde. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | Hämtar FontBBox-värde. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | Hämtar FontBBox-värde. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Hämtar IsFixedPitch-värde. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | Hämtar LineGap-värde. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | Hämtar TypoAscender-värde. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | Hämtar TypoDescender-värde. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | Hämtar TypoLineGap-värde. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | Hämtar UnitsPerEM-värde. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Returnerar ascender för en specifik teckenstorlek. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Returnerar glyph BBox. Returnerar FontBBox om BBox inte var definierad för glyphen. Kan åsidosättas av specifika fontkodningsarvklasser. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Returnerar glyphens bredd enligt glyph-id. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Returnerar kerningvärde för glyphparet. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Returnerar line gap för en specifik teckenstorlek. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Mäter strängen och returnerar strängbredd. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Mäter text som representeras som en array av teckenkoder och returnerar strängbredd. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Ställer in glyfbredd. |

### Se även

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


