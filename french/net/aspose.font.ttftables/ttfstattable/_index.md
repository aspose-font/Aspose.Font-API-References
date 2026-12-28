---
title: "Classe TtfStatTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfTables.TtfStatTable. Représente la TableSTAT des attributs de style de la police OpenType."
type: docs
weight: 1340
url: /fr/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

Représente la table Style Attributes Table(STAT) de la police OpenType.

```csharp
public class TtfStatTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Renvoie le tableau des axes de conception. Le tableau des axes est un tableau de structures de type Enregistrement d'Axe. Spéc.: l'enregistrement d'axe fournit des informations sur un seul axe de conception. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Renvoie le nombre de tables de valeurs d'axe. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Renvoie un tableau de Axis Value Tables. Spec: Axis Value Tables fournissent des détails concernant une valeur d'attribut de style spécifique sur un axe particulier de variation de conception, ou une combinaison de valeurs d'axe de variation de conception, et la relation de ces valeurs aux libellés utilisés comme éléments dans les noms de sous-famille. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Renvoie le nombre d'enregistrements d'axe. Spec: dans une police contenant une table 'fvar', cette valeur doit être supérieure ou égale à la valeur axisCount de la table 'fvar'. Dans toutes les polices, elle doit être supérieure à zéro si axisValueCount est supérieur à zéro. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Spec: Nom utilisé comme solution de secours lorsque la projection des noms dans un modèle de police particulier produit un nom de sous-famille ne contenant que des éléments élidables. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Spec: Identifiant de nom utilisé comme solution de secours lorsque la projection des noms dans un modèle de police particulier produit un nom de sous-famille ne contenant que des éléments élidables. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Obtient le tag de la table. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Ajoute une structure d'enregistrement d'axe à la table. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Ajoute une structure de table de valeurs d'axe à la table. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Supprime tous les enregistrements d'axe de la table. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Supprime toutes les tables de valeurs d'axe de la table. |

## Autres membres

| Nom | Description |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Représente la structure d'enregistrement d'axe. Spec: l'enregistrement d'axe fournit des informations sur un seul axe de conception. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | Représente l'enregistrement AxisValue. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Classe de base pour la structure de table de valeurs d'axe. Spec: Axis Value Tables fournissent des détails concernant une valeur d'attribut de style spécifique sur un axe particulier de variation de conception, ou une combinaison de valeurs d'axe de variation de conception, ainsi que la relation de ces valeurs aux libellés utilisés comme éléments dans les noms de sous-famille. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Spécifie les indicateurs de la table de valeurs d'axe |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Représente le format 1 de la table de valeurs d'axe |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Représente le format 2 de la table de valeurs d'axe. |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Représente le format 3 de la table de valeurs d'axe |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Représente le format 4 de la table de valeurs d'axe |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


