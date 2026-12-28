---
title: "Classe CffFontMetrics"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Cff.CffFontMetrics. Représente les métriques de la police CFF"
type: docs
weight: 40
url: /fr/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

Représente les métriques de police CFF.

```csharp
public class CffFontMetrics : FontMetrics
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Obtient la valeur Ascender. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Obtient la valeur Descender. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | Obtient la valeur de FontBBox. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | Obtient la valeur FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtient la valeur de IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Obtient la valeur de LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Obtient la valeur de TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Obtient la valeur de TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Obtient la valeur de TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | Obtient la valeur de UnitsPerEM. |

## Méthodes

| Nom | Description |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Renvoie l'ascendant pour une taille de police spécifique. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Calcule la matrice de transformation pour le glyphe spécifié par son id. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Renvoie le BBox du glyphe. Renvoie FontBBox si le BBox n'était pas défini pour le glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Renvoie la largeur du glyphe. Peut être remplacée par des héritiers d'encodage de police spécifiques. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Renvoie la valeur de crénage pour la paire de glyphes. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Renvoie l'écart de ligne pour une taille de police spécifique. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Mesure la chaîne et renvoie la largeur de la chaîne. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Définit la largeur du glyphe. |

### Voir aussi

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


