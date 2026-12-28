---
title: "Classe TtfFontMetrics"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Ttf.TtfFontMetrics. Rappresenta le metriche del font TTF"
type: docs
weight: 920
url: /it/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

Rappresenta le metriche del font TTF.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Ottiene il valore ascendente. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Ottiene il valore discendente. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | Ottiene il valore FontBBox. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | Ottiene il valore FontBBox. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Ottiene il valore IsFixedPitch. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | Ottiene il valore LineGap. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | Ottiene il valore TypoAscender. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | Ottiene il valore TypoDescender. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | Ottiene il valore TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | Ottiene il valore UnitsPerEM. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Restituisce l'ascendente per una dimensione del font specifica. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Restituisce il BBox del glifo. Restituisce FontBBox se il BBox non è stato definito per il glifo. Può essere sovrascritto da eredi della codifica del font specifici. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Restituisce la larghezza del glifo per ID glifo. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Restituisce il valore di kerning per la coppia di glifi. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Restituisce il gap di linea per una dimensione del font specifica. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Misura la stringa e restituisce la larghezza della stringa. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Misura il testo rappresentato come array di codici di carattere e restituisce la larghezza della stringa. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Imposta la larghezza del glifo. |

### Vedi anche

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


