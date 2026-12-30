---
title: "Klass TtfHmtxTable"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfHmtxTable-klass. Representerar hmtx‑tabellen i TTF‑fontfilen."
type: docs
weight: 1150
url: /sv/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

Representerar "hmtx"-tabellen i TTF-typsnittsfilen.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | I hmtx‑tabellen kan det finnas fall då det totala antalet glyfer inte är lika med hhea.numberOfHMetrics. För dessa fall innehåller hmtx‑tabellen en extra array 'leftSideBearing' som motsvarar egenskapen [`LeftSidebearings`](./leftsidebearings/). Men glyfer med index från hhea.numOfLongHorMetrics till maxp.numGlyphs har också bredd. Och dessa bredder enligt specifikationen för hmtx‑tabellen har följande värden: "Här antas advanceWidth vara densamma som advanceWidth för det sista elementet ovan". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Hämtar horisontella mått. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Hämtar vänstra sidbäringar. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Hämtar förskjutning från början av sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referens till TTF-tabellarkiv. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Hämtar tabelltagg. |

### Se även

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


