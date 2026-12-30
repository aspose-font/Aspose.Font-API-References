---
title: "Gränssnitt IFontMetrics"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.IFontMetrics-gränssnitt. Definierar ett gränssnitt för verktyg för teckensnittsmått"
type: docs
weight: 540
url: /sv/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Definierar ett gränssnitt för verktyg för teckensnittsmått.

```csharp
public interface IFontMetrics
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Hämtar ascendervärdet för Font i teckenheter. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Hämtar descendervärdet för Font i teckenheter. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Hämtar Fontens begränsningsruta. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Hämtar teckensnittets transformationsmatris. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | Sant, om Fonten är monospaced. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Hämtar LineGap-värdet för Font i Font-enheter. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Hämtar typografiskt ascendervärde för Font i teckenheter. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Hämtar typografiskt descendervärde för Font i teckenheter. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Hämtar typografiskt LineGap-värde för Font i Font-enheter. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Hämtar enheter per em. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Returnerar ascender för en specifik teckenstorlek. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Returnerar descender för en specifik teckenstorlek. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Returnerar glyph BBox. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Returnerar glyphbredd. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Returnerar kerningvärde för glyphparet. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Returnerar typografiskt ascender för specifik Font-storlek. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Returnerar typografiskt descender för specifik Font-storlek. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Returnerar line gap för en specifik teckenstorlek. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Mäter strängen och returnerar strängbredd. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Ställer in glyfbredd. |

### Se även

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


