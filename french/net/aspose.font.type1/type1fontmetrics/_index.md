---
title: "Classe Type1FontMetrics"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Type1.Type1FontMetrics. Représente les métriques de police Type1."
type: docs
weight: 1510
url: /fr/net/aspose.font.type1/type1fontmetrics/
---
## Type1FontMetrics class

Représente les métriques d’une police Type1.

```csharp
public class Type1FontMetrics : FontMetrics
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [Ascender](../../aspose.font.type1/type1fontmetrics/ascender/) { get; } | Obtient la valeur de l'ascendant. |
| [CapHeight](../../aspose.font.type1/type1fontmetrics/capheight/) { get; } | Obtient la valeur de la hauteur des capitales. |
| override [Descender](../../aspose.font.type1/type1fontmetrics/descender/) { get; } | Obtient la valeur du descendant. |
| override [FontBBox](../../aspose.font.type1/type1fontmetrics/fontbbox/) { get; } | Obtient la valeur de FontBBox. |
| override [FontMatrix](../../aspose.font.type1/type1fontmetrics/fontmatrix/) { get; } | Obtient la matrice de transformation de la police. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtient la valeur de IsFixedPitch. |
| [ItalicAngle](../../aspose.font.type1/type1fontmetrics/italicangle/) { get; } | Obtient la valeur de l'angle italique. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Obtient la valeur de LineGap. |
| [StdHW](../../aspose.font.type1/type1fontmetrics/stdhw/) { get; } | Obtient la valeur StdHW. |
| [StdVW](../../aspose.font.type1/type1fontmetrics/stdvw/) { get; } | Obtient la valeur StdVW. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Obtient la valeur de TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Obtient la valeur de TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Obtient la valeur de TypoLineGap. |
| [UnderlinePosition](../../aspose.font.type1/type1fontmetrics/underlineposition/) { get; } | Obtient la valeur de la position du soulignement. |
| [UnderlineThickness](../../aspose.font.type1/type1fontmetrics/underlinethickness/) { get; } | Obtient la valeur de l'épaisseur du soulignement. |
| override [UnitsPerEM](../../aspose.font.type1/type1fontmetrics/unitsperem/) { get; set; } | Obtient la valeur UnitsPerEM du soulignement. |
| [Weight](../../aspose.font.type1/type1fontmetrics/weight/) { get; } | Obtient le poids. |
| [XHeight](../../aspose.font.type1/type1fontmetrics/xheight/) { get; } | Obtient la valeur XHeight. |

## Méthodes

| Nom | Description |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Renvoie l'ascendant pour une taille de police spécifique. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Renvoie le BBox du glyphe. Renvoie FontBBox si le BBox n'était pas défini pour le glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques. |
| override [GetGlyphWidth](../../aspose.font.type1/type1fontmetrics/getglyphwidth/)(GlyphId) | Renvoie la largeur du glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Renvoie la valeur de crénage pour la paire de glyphes. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Renvoie le descendant pour une taille de police spécifique. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Renvoie l'écart de ligne pour une taille de police spécifique. |
| override [MeasureString](../../aspose.font.type1/type1fontmetrics/measurestring/)(string, double) | Mesure la chaîne et renvoie la largeur de la chaîne. |
| override [SetGlyphWidth](../../aspose.font.type1/type1fontmetrics/setglyphwidth/)(GlyphId, double) | Définit la largeur du glyphe. Non pris en charge actuellement. |

### Voir aussi

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


