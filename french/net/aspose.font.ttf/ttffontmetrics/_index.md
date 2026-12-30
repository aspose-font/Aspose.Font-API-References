---
title: "Classe TtfFontMetrics"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Ttf.TtfFontMetrics. Représente les métriques de police TTF"
type: docs
weight: 920
url: /fr/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

Représente les métriques de la police TTF.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Obtient la valeur de l'ascendant. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Obtient la valeur du descendant. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | Obtient la valeur de FontBBox. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | Obtient la valeur de FontBBox. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtient la valeur de IsFixedPitch. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | Obtient la valeur de LineGap. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | Obtient la valeur de TypoAscender. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | Obtient la valeur de TypoDescender. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | Obtient la valeur de TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | Obtient la valeur de UnitsPerEM. |

## Méthodes

| Nom | Description |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Renvoie l'ascendant pour une taille de police spécifique. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Renvoie le BBox du glyphe. Renvoie FontBBox si le BBox n'était pas défini pour le glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Renvoie la largeur du glyphe par son identifiant. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Renvoie la valeur de crénage pour la paire de glyphes. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Renvoie l'écart de ligne pour une taille de police spécifique. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Mesure la chaîne et renvoie la largeur de la chaîne. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Mesure le texte représenté sous forme de tableau de codes de caractères et renvoie la largeur de la chaîne. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Définit la largeur du glyphe. |

### Voir aussi

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


