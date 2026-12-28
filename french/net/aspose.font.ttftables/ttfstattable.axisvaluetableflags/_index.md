---
title: "Enum TtfStatTable.AxisValueTableFlags"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags enum. Spécifie les indicateurs de la table de valeurs d'axe"
type: docs
weight: 1380
url: /fr/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Spécifie les indicateurs de la table de valeurs d'axe

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Si défini, cette table de valeurs d'axe fournit des informations de valeur d'axe applicables aux autres polices de la même famille de polices. Elle est utilisée si les autres polices ont été publiées plus tôt et n'incluaient pas d'informations sur les valeurs pour un axe donné. Si les versions plus récentes des autres polices incluent elles-mêmes ces informations et sont présentes, alors cette table est ignorée. |
| ElidableAxisValueName | `2` | Si défini, cela indique que la valeur d'axe représente la valeur « normale » pour l'axe et peut être omise lors de la composition des chaînes de nom. |
| Reserved | `FFFC` | Réservé pour une utilisation future |

### Voir aussi

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


