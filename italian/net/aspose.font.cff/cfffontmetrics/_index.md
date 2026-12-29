---
title: "Classe CffFontMetrics"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Cff.CffFontMetrics. Rappresenta le metriche del font CFF"
type: docs
weight: 40
url: /it/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

Rappresenta le metriche del font CFF.

```csharp
public class CffFontMetrics : FontMetrics
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Ottiene il valore Ascender. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Ottiene il valore Descender. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | Ottiene il valore FontBBox. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | Ottiene il valore FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Ottiene il valore IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Ottiene il valore LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Ottiene il valore TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Ottiene il valore TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Ottiene il valore TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | Ottiene il valore UnitsPerEM. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Restituisce l'ascendente per una dimensione del font specifica. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Calcola la matrice di trasformazione per il glifo specificato dall'ID. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Restituisce il BBox del glifo. Restituisce FontBBox se il BBox non è stato definito per il glifo. Può essere sovrascritto da eredi della codifica del font specifici. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Restituisce la larghezza del glifo. Può essere sovrascritta da eredi specifici della codifica del font. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Restituisce il valore di kerning per la coppia di glifi. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Restituisce il gap di linea per una dimensione del font specifica. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Misura la stringa e restituisce la larghezza della stringa. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Imposta la larghezza del glifo. |

### Vedi anche

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


