---
title: "Classe TtfHeadTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfTables.TtfHeadTable. Représente la table head du fichier de police TTF."
type: docs
weight: 1130
url: /fr/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

Représente la table \"head\" du fichier de police TTF.

```csharp
public class TtfHeadTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | Obtient uint32 checkSumAdjustment. Pour calculer : réglez‑le à 0, calculez la somme de contrôle pour la table 'head' et placez‑la dans le répertoire de la table, additionnez l’ensemble de la police en tant que uint32, puis stockez B1B0AFBA - somme. La somme de contrôle pour la table 'head' ne sera pas erronée. C’est correct. |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | Obtient longDateTime créé, date internationale. |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | Obtient uint16 flags. |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | Obtient int16 fontDirectionHint. 0 Glyphes directionnels mixtes ; 1 Seulement les glyphes fortement de gauche à droite ; 2 Comme 1 mais contient également des neutres ; -1 Seulement les glyphes fortement de droite à gauche ; -2 Comme -1 mais contient également des neutres. |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | Obtient fixed fontRevision défini par le fabricant de la police. |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | Obtient int16 glyphDataFormat 0 pour le format actuel. |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | Obtient int16 indexToLocFormat 0 pour les décalages courts, 1 pour les longs. |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | Obtient uint16 lowestRecPPEM plus petite taille lisible en pixels. |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | Obtient uint16 macStyle. |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | Obtient uint32 magicNumber défini à 0x5F0F3CF5. |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | Obtient longDateTime modifié, date internationale. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | Obtient uint16 unitsPerEm plage de 64 à 16384. |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | Version fixe 0x00010000 si (version 1.0). |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | Obtient FWord xMax pour toutes les boîtes englobantes des glyphes. |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | Obtient FWord xMin pour toutes les boîtes englobantes des glyphes. |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | Obtient FWord yMax pour toutes les boîtes englobantes des glyphes. |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | Obtient FWord yMin pour toutes les boîtes englobantes des glyphes. |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | Obtient le tag de la table. |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


