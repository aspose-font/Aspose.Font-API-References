---
title: "Classe TtfPostTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfTables.TtfPostTable. Représente la table post du fichier de police TTF"
type: docs
weight: 1320
url: /fr/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

Représente la table \"post\" du fichier de police TTF.

```csharp
public class TtfPostTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Obtient le format fixe (version) de cette table. Obsolète, utilisez la propriété [`TableFormat`](./tableformat/). |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Indique qu’aucune information de nom PostScript n’est fournie pour les glyphes de ce fichier de police. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | Obtient le uint32 isFixedPitch. 0 si la police est à espacement proportionnel, non‑zéro si la police n’est pas à espacement proportionnel (c’est‑à‑dire à chasse fixe). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Obtient l’italicAngle fixe. Angle italique en degrés. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | Obtient uint32 maxMemType1 Utilisation maximale de la mémoire lorsqu'une police TrueType est téléchargée en tant que police Type 1. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | Obtient uint32 maxMemType42 Utilisation maximale de la mémoire lorsqu'une police TrueType est téléchargée en tant que police Type 42. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | Obtient uint32 minMemType1 Utilisation minimale de la mémoire lorsqu'une police TrueType est téléchargée en tant que police Type 1. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | Obtient uint32 minMemType42 Utilisation minimale de la mémoire lorsqu'une police TrueType est téléchargée en tant que police Type 42. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Obtient le format fixe (version) de cette table. Utilisez les propriétés MajorNumber et MinorNUmber de l'objet [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) en notation hexadécimale pour détecter la version utilisée. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | Obtient la valeur FWord underlinePosition. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | Obtient la valeur FWord underlineThickness. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Obtient le tag de la table. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Obtient le tableau des index de glyphes par nom de glyphe |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Obtient l'index du glyphe par nom de glyphe. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Obtient le nom du glyphe par index de glyphe. |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


