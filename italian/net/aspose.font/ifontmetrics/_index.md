---
title: "Interfaccia IFontMetrics"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Interfaccia Aspose.Font.IFontMetrics. Definisce un'interfaccia per gli strumenti di metriche dei Font"
type: docs
weight: 540
url: /it/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Definisce un'interfaccia per gli strumenti di metriche dei Font.

```csharp
public interface IFontMetrics
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Ottiene il valore ascendente del Font in unità del font. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Ottiene il valore discendente del Font in unità del font. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Ottiene il riquadro di delimitazione del Font. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Ottiene la matrice di trasformazione del Font. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | True, se il Font è monospazio. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Ottiene il valore LineGap del Font in unità del Font. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Ottiene il valore ascendente tipografico del Font in unità del font. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Ottiene il valore discendente tipografico del Font in unità del Font. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Ottiene il valore LineGap tipografico del Font in unità del Font. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Ottiene le unità per em. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Restituisce l'ascendente per una dimensione del font specifica. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Restituisce il BBox del glifo. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Restituisce la larghezza del glifo. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Restituisce il valore di kerning per la coppia di glifi. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Restituisce l'ascendente tipografico per una dimensione specifica del Font. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Restituisce il discendente tipografico per una dimensione specifica del Font. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Restituisce il gap di linea per una dimensione del font specifica. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Misura la stringa e restituisce la larghezza della stringa. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Imposta la larghezza del glifo. |

### Vedi anche

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


