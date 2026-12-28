---
title: "Classe FontMetrics"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.FontMetrics. Représente les métriques de Font"
type: docs
weight: 360
url: /fr/net/aspose.font/fontmetrics/
---
## FontMetrics class

Représente les métriques de la police.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Obtient la valeur Ascender. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Obtient la valeur Descender. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | Obtient la valeur de FontBBox. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | Obtient la valeur FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtient la valeur de IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Obtient la valeur de LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Obtient la valeur de TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Obtient la valeur de TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Obtient la valeur de TypoLineGap. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | Obtient la valeur de UnitsPerEM. |

## Méthodes

| Nom | Description |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Renvoie l'ascendant pour une taille de police spécifique. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Renvoie le BBox du glyphe. Renvoie FontBBox si le BBox n'était pas défini pour le glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Renvoie la largeur du glyphe. Peut être remplacée par des héritiers d'encodage de font spécifiques. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Renvoie la valeur de crénage pour la paire de glyphes. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Renvoie l'écart de ligne pour une taille de police spécifique. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Mesure la chaîne et renvoie la largeur de la chaîne. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Définit la largeur du glyphe. |

### Voir aussi

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


