---
title: "Classe FontMetrics"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.FontMetrics. Rappresenta le metriche del Font"
type: docs
weight: 360
url: /it/net/aspose.font/fontmetrics/
---
## FontMetrics class

Rappresenta le metriche del Font.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Ottiene il valore Ascender. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Ottiene il valore Descender. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | Ottiene il valore FontBBox. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | Ottiene il valore FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Ottiene il valore IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Ottiene il valore LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Ottiene il valore TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Ottiene il valore TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Ottiene il valore TypoLineGap. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | Ottiene il valore UnitsPerEM. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Restituisce l'ascendente per una dimensione del font specifica. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Restituisce il BBox del glifo. Restituisce FontBBox se il BBox non è stato definito per il glifo. Può essere sovrascritto da eredi della codifica del font specifici. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Restituisce la larghezza del glifo. Può essere sovrascritto da eredi di codifiche di font specifiche. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Restituisce il valore di kerning per la coppia di glifi. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Restituisce il gap di linea per una dimensione del font specifica. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Misura la stringa e restituisce la larghezza della stringa. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Imposta la larghezza del glifo. |

### Vedi anche

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


