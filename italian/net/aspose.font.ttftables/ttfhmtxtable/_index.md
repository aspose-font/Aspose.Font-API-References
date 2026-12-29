---
title: "Classe TtfHmtxTable"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Aspose.Font.TtfTables.TtfHmtxTable classe. Rappresenta la tabella hmtx del file di font TTF."
type: docs
weight: 1150
url: /it/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

Rappresenta la tabella "hmtx" del file di font TTF.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | Nella tabella hmtx possono verificarsi casi in cui il numero totale di glifi non è uguale a hhea.numberOfHMetrics. Per questi casi la tabella hmtx contiene un array aggiuntivo 'leftSideBearing' che corrisponde alla proprietà [`LeftSidebearings`](./leftsidebearings/). Tuttavia i glifi con indici da hhea.numOfLongHorMetrics a maxp.numGlyphs hanno anche larghezze. E queste larghezze, secondo la specifica per la tabella hmtx, hanno i seguenti valori: "Qui l'advanceWidth è considerato uguale all'advanceWidth dell'ultima voce sopra". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Ottiene le metriche orizzontali. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Ottiene le sporgenze laterali sinistre. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ottiene l'offset dall'inizio di sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Riferimento al repository della tabella TTF. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Ottiene il tag della tabella. |

### Vedi anche

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


