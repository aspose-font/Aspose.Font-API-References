---
title: "Classe TtfMaxpTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfTables.TtfMaxpTable. Représente la table maxp du fichier de police TTF."
type: docs
weight: 1210
url: /fr/net/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class

Représente la table \"maxp\" du fichier de police TTF.

```csharp
public class TtfMaxpTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [MaxComponentContours](../../aspose.font.ttftables/ttfmaxptable/maxcomponentcontours/) { get; } | Obtient les contours uint16 maxComponentContours dans le glyphe composé. |
| [MaxComponentDepth](../../aspose.font.ttftables/ttfmaxptable/maxcomponentdepth/) { get; } | Obtient les niveaux de récursion uint16 maxComponentDepth, définis à 0 si la police ne contient que des glyphes simples. |
| [MaxComponentElements](../../aspose.font.ttftables/ttfmaxptable/maxcomponentelements/) { get; } | Obtient le nombre uint16 maxComponentElements de glyphes référencés au niveau supérieur. |
| [MaxComponentPoints](../../aspose.font.ttftables/ttfmaxptable/maxcomponentpoints/) { get; } | Obtient uint16 maxComponentPoints points dans un glyphe composé. |
| [MaxContours](../../aspose.font.ttftables/ttfmaxptable/maxcontours/) { get; } | Obtient uint16 maxContours contours dans un glyphe non composé. |
| [MaxFunctionDefs](../../aspose.font.ttftables/ttfmaxptable/maxfunctiondefs/) { get; } | Obtient uint16 maxFunctionDefs nombre de FDEFs. |
| [MaxInstructionDefs](../../aspose.font.ttftables/ttfmaxptable/maxinstructiondefs/) { get; } | Obtient uint16 maxInstructionDefs nombre d'IDEFs. |
| [MaxPoints](../../aspose.font.ttftables/ttfmaxptable/maxpoints/) { get; } | Obtient uint16 maxPoints points dans un glyphe non composé. |
| [MaxSizeOfInstructions](../../aspose.font.ttftables/ttfmaxptable/maxsizeofinstructions/) { get; } | Obtient uint16 maxSizeOfInstructions nombre d'octets pour les instructions du glyphe. |
| [MaxStackElements](../../aspose.font.ttftables/ttfmaxptable/maxstackelements/) { get; } | Obtient uint16 maxStackElements profondeur maximale de la pile. |
| [MaxStorage](../../aspose.font.ttftables/ttfmaxptable/maxstorage/) { get; } | Obtient uint16 maxStorage nombre d'emplacements de la zone de stockage. |
| [MaxTwilightPoints](../../aspose.font.ttftables/ttfmaxptable/maxtwilightpoints/) { get; } | Obtient uint16 maxTwilightPoints points utilisés dans la zone crépusculaire (Z0). |
| [MaxZones](../../aspose.font.ttftables/ttfmaxptable/maxzones/) { get; } | Obtient uint16 maxZones fixé à 2. |
| [NumGlyphs](../../aspose.font.ttftables/ttfmaxptable/numglyphs/) { get; } | Obtient uint16 numGlyphs le nombre de glyphes dans la police. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TableVersion](../../aspose.font.ttftables/ttfmaxptable/tableversion/) { get; } | Obtient la version du format. Utilisez les propriétés MajorNumber et MinorNUmber de l'objet [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) en notation hexadécimale pour détecter la version utilisée. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| [Version](../../aspose.font.ttftables/ttfmaxptable/version/) { get; } | Obtient la version fixe 0x00010000 si (version 1.0). Obsolète, utilisez la propriété [`TableVersion`](./tableversion/) à la place. |
| static [Tag](../../aspose.font.ttftables/ttfmaxptable/tag/) { get; } | Obtient le tag de la table. |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


