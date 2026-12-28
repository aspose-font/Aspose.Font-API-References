---
title: "Classe Type1FontMetrics"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Type1.Type1FontMetrics. Rappresenta le metriche del Font Type1"
type: docs
weight: 1510
url: /it/net/aspose.font.type1/type1fontmetrics/
---
## Type1FontMetrics class

Rappresenta le metriche del font Type1.

```csharp
public class Type1FontMetrics : FontMetrics
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Ascender](../../aspose.font.type1/type1fontmetrics/ascender/) { get; } | Ottiene il valore ascendente. |
| [CapHeight](../../aspose.font.type1/type1fontmetrics/capheight/) { get; } | Ottiene il valore dell'altezza delle maiuscole. |
| override [Descender](../../aspose.font.type1/type1fontmetrics/descender/) { get; } | Ottiene il valore discendente. |
| override [FontBBox](../../aspose.font.type1/type1fontmetrics/fontbbox/) { get; } | Ottiene il valore FontBBox. |
| override [FontMatrix](../../aspose.font.type1/type1fontmetrics/fontmatrix/) { get; } | Ottiene la matrice di trasformazione del Font. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Ottiene il valore IsFixedPitch. |
| [ItalicAngle](../../aspose.font.type1/type1fontmetrics/italicangle/) { get; } | Ottiene il valore dell'angolo italic. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Ottiene il valore LineGap. |
| [StdHW](../../aspose.font.type1/type1fontmetrics/stdhw/) { get; } | Ottiene il valore StdHW. |
| [StdVW](../../aspose.font.type1/type1fontmetrics/stdvw/) { get; } | Ottiene il valore StdVW. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Ottiene il valore TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Ottiene il valore TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Ottiene il valore TypoLineGap. |
| [UnderlinePosition](../../aspose.font.type1/type1fontmetrics/underlineposition/) { get; } | Ottiene il valore della posizione di sottolineatura. |
| [UnderlineThickness](../../aspose.font.type1/type1fontmetrics/underlinethickness/) { get; } | Ottiene il valore dello spessore della sottolineatura. |
| override [UnitsPerEM](../../aspose.font.type1/type1fontmetrics/unitsperem/) { get; set; } | Ottiene il valore UnitsPerEM della sottolineatura. |
| [Weight](../../aspose.font.type1/type1fontmetrics/weight/) { get; } | Ottiene il peso. |
| [XHeight](../../aspose.font.type1/type1fontmetrics/xheight/) { get; } | Ottiene il valore XHeight. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Restituisce l'ascendente per una dimensione del font specifica. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Restituisce il BBox del glifo. Restituisce FontBBox se il BBox non è stato definito per il glifo. Può essere sovrascritto da eredi della codifica del font specifici. |
| override [GetGlyphWidth](../../aspose.font.type1/type1fontmetrics/getglyphwidth/)(GlyphId) | Restituisce la larghezza del glifo. Può essere sovrascritto da eredi di codifica del font specifici. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Restituisce il valore di kerning per la coppia di glifi. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Restituisce il discendente per una dimensione del font specifica. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Restituisce il gap di linea per una dimensione del font specifica. |
| override [MeasureString](../../aspose.font.type1/type1fontmetrics/measurestring/)(string, double) | Misura la stringa e restituisce la larghezza della stringa. |
| override [SetGlyphWidth](../../aspose.font.type1/type1fontmetrics/setglyphwidth/)(GlyphId, double) | Imposta la larghezza del glifo. Non supportato al momento. |

### Vedi anche

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


