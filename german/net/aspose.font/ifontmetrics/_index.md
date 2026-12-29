---
title: "Schnittstelle IFontMetrics"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.IFontMetrics‑Schnittstelle. Definiert eine Schnittstelle für Schriftmetrik‑Werkzeuge"
type: docs
weight: 540
url: /de/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Definiert eine Schnittstelle für Font-Metrik-Tools.

```csharp
public interface IFontMetrics
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Liefert den Aufstiegswert der Schrift in Schrift‑Einheiten. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Liefert den Abstiegwert der Schrift in Schrift‑Einheiten. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Liefert das Begrenzungsfeld der Schrift. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Liest die Transformationsmatrix der Schriftart. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | Wahr, wenn die Schrift monospaced ist. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Liefert den LineGap‑Wert der Schrift in Schrift‑Einheiten. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Liefert den typografischen Aufstiegswert der Schrift in Schrift‑Einheiten. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Liefert den typografischen Abstiegwert der Schrift in Schrift‑Einheiten. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Liefert den typografischen LineGap‑Wert der Schrift in Schrift‑Einheiten. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Liefert Einheiten pro Em. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Gibt den Ascender für eine bestimmte Schriftgröße zurück. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Gibt den Descender für eine bestimmte Schriftgröße zurück. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Gibt das Glyph‑BBox zurück. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Gibt die Glyph‑Breite zurück. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Gibt den Kerning-Wert für das Glyphenpaar zurück. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Gibt den typografischen Aufstieg für eine bestimmte Schriftgröße zurück. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Gibt den typografischen Abstieg für eine bestimmte Schriftgröße zurück. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Gibt den Zeilenabstand für eine bestimmte Schriftgröße zurück. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Misst die Zeichenkette und gibt die Zeichenkettenbreite zurück. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Setzt die Glyphenbreite. |

### Siehe auch

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


