---
title: "TtfHmtxTable.AdditionalAdvanceWidth"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Propriété TtfHmtxTable. Dans la table hmtx, il peut y avoir des cas où le nombre total de glyphes n’est pas égal à hhea.numberOfHMetrics. Dans ces cas, la table hmtx contient un tableau supplémentaire leftSideBearing qui correspond à la propriété LeftSidebearings. Cependant, les glyphes dont les index vont de hhea.numOfLongHorMetrics à maxp.numGlyphs possèdent également des largeurs. Et ces largeurs, conformément à la spécification de la table hmtx, ont les valeurs suivantes : ici, l’advanceWidth est supposé être identique à l’advanceWidth de la dernière entrée ci‑dessus."
type: docs
weight: 10
url: /fr/net/aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/
---
## TtfHmtxTable.AdditionalAdvanceWidth property

Dans la table hmtx, il peut y avoir des cas où le nombre total de glyphes n’est pas égal à hhea.numberOfHMetrics. Dans ces cas, la table hmtx contient un tableau supplémentaire 'leftSideBearing' qui correspond à la propriété [`LeftSidebearings`](../leftsidebearings/). Cependant, les glyphes dont les index vont de hhea.numOfLongHorMetrics à maxp.numGlyphs possèdent également des largeurs. Et ces largeurs, conformément à la spécification de la table hmtx, ont les valeurs suivantes : « Ici, l’advanceWidth est supposé être identique à l’advanceWidth de la dernière entrée ci‑dessus ».

```csharp
public ushort AdditionalAdvanceWidth { get; }
```

### Voir aussi

* class [TtfHmtxTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


