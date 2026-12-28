---
title: "TtfHmtxTable.AdditionalAdvanceWidth"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Proprietà TtfHmtxTable. Nella tabella hmtx potrebbero esserci i casi in cui il numero totale di glifi non è uguale a hhea.numberOfHMetrics. Per questi casi la tabella hmtx contiene un array aggiuntivo leftSideBearing che corrisponde alla proprietà LeftSidebearings. Tuttavia i glifi con indici da hhea.numOfLongHorMetrics a maxp.numGlyphs hanno anche larghezze. E queste larghezze, in conformità alla specifica per la tabella hmtx, hanno i seguenti valori. Qui l'advanceWidth è considerato uguale all'advanceWidth dell'ultima voce sopra."
type: docs
weight: 10
url: /it/net/aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/
---
## TtfHmtxTable.AdditionalAdvanceWidth property

Nella tabella hmtx potrebbero esserci i casi in cui il numero totale di glifi non è uguale a hhea.numberOfHMetrics. Per questi casi la tabella hmtx contiene un array aggiuntivo 'leftSideBearing' che corrisponde alla proprietà [`LeftSidebearings`](../leftsidebearings/). Tuttavia i glifi con indici da hhea.numOfLongHorMetrics a maxp.numGlyphs hanno anche larghezze. E queste larghezze, in conformità alla specifica per la tabella hmtx, hanno i seguenti valori: "Qui l'advanceWidth è considerato uguale all'advanceWidth dell'ultima voce sopra".

```csharp
public ushort AdditionalAdvanceWidth { get; }
```

### Vedi anche

* class [TtfHmtxTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


