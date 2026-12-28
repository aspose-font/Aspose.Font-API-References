---
title: "TtfHmtxTable.AdditionalAdvanceWidth"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfHmtxTable egenskap. I hmtx‑tabellen kan det finnas fall där det totala antalet glyfer inte är lika med hhea.numberOfHMetrics. För dessa fall innehåller hmtx‑tabellen en extra array leftSideBearing som motsvarar egenskapen LeftSidebearings. Men glyfer med index från hhea.numOfLongHorMetrics till maxp.numGlyphs har också breddvärden. Och dessa breddvärden, i enlighet med specifikationen för hmtx‑tabellen, har följande värden: Här antas advanceWidth vara samma som advanceWidth för det sista elementet ovan."
type: docs
weight: 10
url: /sv/net/aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/
---
## TtfHmtxTable.AdditionalAdvanceWidth property

I hmtx‑tabellen kan det finnas fall där det totala antalet glyfer inte är lika med hhea.numberOfHMetrics. För dessa fall innehåller hmtx‑tabellen en extra array 'leftSideBearing' som motsvarar egenskapen [`LeftSidebearings`](../leftsidebearings/). Men glyfer med index från hhea.numOfLongHorMetrics till maxp.numGlyphs har också breddvärden. Och dessa breddvärden, i enlighet med specifikationen för hmtx‑tabellen, har följande värden: "Här antas advanceWidth vara samma som advanceWidth för det sista elementet ovan".

```csharp
public ushort AdditionalAdvanceWidth { get; }
```

### Se även

* class [TtfHmtxTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


