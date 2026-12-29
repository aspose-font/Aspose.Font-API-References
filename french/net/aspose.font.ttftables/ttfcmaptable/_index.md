---
title: "Classe TtfCMapTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.TtfTables.TtfCMapTable classe. Représente la table cmap du fichier de police TTF."
type: docs
weight: 1040
url: /fr/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

Représente la table "cmap" du fichier de police TTF.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Obtient le tag de la table. |

## Méthodes

| Nom | Description |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Recherche et renvoie le CMap Unicode. s'il existe un CMap ucs-4 - le renvoie en premier ; sinon - renvoie tout CMap Unicode qu'il peut trouver. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | Renvoie toutes les sous‑tables de la table CMap. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | Renvoie les sous‑tables CMap pour planformId et platformSpecificId. |

## Autres membres

| Nom | Description |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | Fournit des informations brèves sur la sous-table CMap. |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


