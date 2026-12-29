---
title: "Klasse TtfFontMetrics"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Ttf.TtfFontMetrics Klasse. Stellt die TTF-Schriftmetriken dar"
type: docs
weight: 920
url: /de/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

Stellt TTF-Schriftmetriken dar.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Liefert den Ascender-Wert. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Liefert den Descender-Wert. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | Liefert den FontBBox-Wert. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | Liefert den FontBBox-Wert. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Liefert den IsFixedPitch-Wert. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | Liefert den LineGap-Wert. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | Liefert den TypoAscender-Wert. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | Liefert den TypoDescender-Wert. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | Liefert den TypoLineGap-Wert. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | Liefert den UnitsPerEM-Wert. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Gibt den Ascender für eine bestimmte Schriftgröße zurück. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Gibt das Glyphen-BBox zurück. Gibt FontBBox zurück, falls das BBox für die Glyphe nicht definiert wurde. Kann von spezifischen Schriftkodierungs‑Erben überschrieben werden. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Gibt die Breite der Glyphe anhand der Glyphen-ID zurück. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Gibt den Kerning-Wert für das Glyphenpaar zurück. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Gibt den Zeilenabstand für eine bestimmte Schriftgröße zurück. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Misst die Zeichenkette und gibt die Zeichenkettenbreite zurück. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Misst Text, der als Array von Zeichen­codes dargestellt ist, und gibt die Zeichenkettenbreite zurück. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Setzt die Glyphenbreite. |

### Siehe auch

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


