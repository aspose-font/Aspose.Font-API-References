---
title: "Klasse CffFontMetrics"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Cff.CffFontMetrics‑Klasse. Repräsentiert CFF‑Schriftmetriken"
type: docs
weight: 40
url: /de/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

Stellt die CFF‑Font‑Metriken dar.

```csharp
public class CffFontMetrics : FontMetrics
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Liefert den Ascender‑Wert. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Liefert den Descender‑Wert. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | Liefert den FontBBox-Wert. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | Liefert den FontMatrix‑Wert. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Liefert den IsFixedPitch-Wert. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Liefert den LineGap-Wert. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Liefert den TypoAscender-Wert. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Liefert den TypoDescender-Wert. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Liefert den TypoLineGap-Wert. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | Liefert den UnitsPerEM-Wert. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Gibt den Ascender für eine bestimmte Schriftgröße zurück. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Berechnet die Transformationsmatrix für das durch die ID angegebene Glyph. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Gibt das Glyphen-BBox zurück. Gibt FontBBox zurück, falls das BBox für die Glyphe nicht definiert wurde. Kann von spezifischen Schriftkodierungs‑Erben überschrieben werden. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Gibt die Glyph‑Breite zurück. Kann von spezifischen Schriftkodierungs‑Erben überschrieben werden. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Gibt den Kerning-Wert für das Glyphenpaar zurück. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Gibt den Zeilenabstand für eine bestimmte Schriftgröße zurück. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Misst die Zeichenkette und gibt die Zeichenkettenbreite zurück. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Setzt die Glyphenbreite. |

### Siehe auch

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


