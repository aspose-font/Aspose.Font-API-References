---
title: "Énumération TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Énumération Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags. Indicateurs décrivant le comportement souhaité du rasteriseur"
type: docs
weight: 1110
url: /fr/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

Indicateurs décrivant le comportement souhaité du rasteriseur.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| neither | `0` | Optionnel pour les très grandes tailles, généralement ppem&gt;2048 |
| GASP_GRIDFIT | `1` | Utiliser le gridfitting |
| GASP_DOGRAY | `2` | Utiliser le rendu en niveaux de gris |
| GASP_SYMMETRIC_GRIDFIT | `4` | Utiliser le gridfitting avec lissage symétrique ClearType. Pris en charge uniquement dans la version 1 « gasp » |
| GASP_SYMMETRIC_SMOOTHING | `8` | Utiliser le lissage le long de plusieurs axes avec ClearType®. Pris en charge uniquement dans la version 1 « gasp » |
| Reserved | `FFF0` | Indicateurs réservés — définis à 0 |

### Voir aussi

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


