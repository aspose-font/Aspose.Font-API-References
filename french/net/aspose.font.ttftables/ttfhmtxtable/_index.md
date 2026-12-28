---
title: "Classe TtfHmtxTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfTables.TtfHmtxTable. Représente la table hmtx du fichier de police TTF"
type: docs
weight: 1150
url: /fr/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

Représente la table \"hmtx\" du fichier de police TTF.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | Dans la table hmtx, il peut y avoir des cas où le nombre total de glyphes n’est pas égal à hhea.numberOfHMetrics. Dans ces cas, la table hmtx contient un tableau supplémentaire 'leftSideBearing' qui correspond à la propriété [`LeftSidebearings`](./leftsidebearings/). Mais les glyphes dont les index vont de hhea.numOfLongHorMetrics à maxp.numGlyphs ont également des largeurs. Et ces largeurs, conformément à la spécification de la table hmtx, ont les valeurs suivantes : "Ici, l'avanceWidth est supposée être la même que l'avanceWidth de la dernière entrée ci‑dessus". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Obtient les métriques horizontales. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Obtient les marges latérales gauche. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Obtient le tag de la table. |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


