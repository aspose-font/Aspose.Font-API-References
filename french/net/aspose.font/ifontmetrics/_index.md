---
title: "Interface IFontMetrics"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Interface Aspose.Font.IFontMetrics. Définit une interface pour les outils de métriques de Font"
type: docs
weight: 540
url: /fr/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Définit une interface pour les outils de métriques Font.

```csharp
public interface IFontMetrics
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Obtient la valeur d'ascender du Font en unités de police. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Obtient la valeur de descender du Font en unités de police. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Obtient la boîte englobante du Font. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Obtient la matrice de transformation de la police. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | Vrai, si le Font est à chasse fixe. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Obtient la valeur LineGap du Font en unités de Font. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Obtient la valeur typographique d'ascender du Font en unités de police. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Obtient la valeur typographique de descender du Font en unités de Font. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Obtient la valeur typographique LineGap du Font en unités de Font. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Obtient les unités par em. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Renvoie l'ascendant pour une taille de police spécifique. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Renvoie le BBox du glyphe. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Renvoie la largeur du glyphe. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Renvoie la valeur de crénage pour la paire de glyphes. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Renvoie l'ascender typographique pour une taille de Font spécifique. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Renvoie le descender typographique pour une taille de Font spécifique. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Renvoie l'écart de ligne pour une taille de police spécifique. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Mesure la chaîne et renvoie la largeur de la chaîne. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Définit la largeur du glyphe. |

### Voir aussi

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


