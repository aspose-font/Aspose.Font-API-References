---
title: "Klasse FontMetrics"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.FontMetrics‑Klasse. Stellt Schriftmetriken dar"
type: docs
weight: 360
url: /de/net/aspose.font/fontmetrics/
---
## FontMetrics class

Stellt Font-Metriken dar.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Liefert den Ascender‑Wert. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Liefert den Descender‑Wert. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | Liefert den FontBBox-Wert. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | Liefert den FontMatrix‑Wert. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Liefert den IsFixedPitch-Wert. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Liefert den LineGap-Wert. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Liefert den TypoAscender-Wert. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Liefert den TypoDescender-Wert. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Liefert den TypoLineGap-Wert. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | Liefert den UnitsPerEM-Wert. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Gibt den Ascender für eine bestimmte Schriftgröße zurück. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Gibt das Glyphen-BBox zurück. Gibt FontBBox zurück, falls das BBox für die Glyphe nicht definiert wurde. Kann von spezifischen Schriftkodierungs‑Erben überschrieben werden. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Gibt die Glyph‑Breite zurück. Kann von spezifischen Schriftkodierungs‑Erben überschrieben werden. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Gibt den Kerning-Wert für das Glyphenpaar zurück. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Gibt den Zeilenabstand für eine bestimmte Schriftgröße zurück. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Misst die Zeichenkette und gibt die Zeichenkettenbreite zurück. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Setzt die Glyphenbreite. |

### Siehe auch

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


