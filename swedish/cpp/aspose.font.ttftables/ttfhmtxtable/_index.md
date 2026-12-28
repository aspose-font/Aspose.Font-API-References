---
title: "Aspose::Font::TtfTables::TtfHmtxTable klass"
linktitle: "TtfHmtxTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfHmtxTable klass. Representerar \"hmtx\"-tabellen i TTF-fontfilen i C++."
type: docs
weight: 900
url: /sv/cpp/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class


Representerar "hmtx"-tabellen i TTF-[Font](../../aspose.font/font/)-filen.

```cpp
class TtfHmtxTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [LongHorMetric](./longhormetric/)
* Class [MetricList](./metriclist/)
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_AdditionalAdvanceWidth](./get_additionaladvancewidth/)() | I hmtx-tabellen kan det finnas fall då det totala antalet glyfer inte är lika med hhea.numberOfHMetrics. I sådana fall innehåller hmtx-tabellen en extra array 'leftSideBearing' som motsvarar egenskapen [LeftSidebearings](../). Men glyfer med index från hhea.numOfLongHorMetrics till maxp.numGlyphs har också breddvärden. Och dessa breddvärden, i enlighet med specifikationen för hmtx-tabellen, har följande värde: "Här antas advanceWidth vara samma som advanceWidth för det sista elementet ovan". |
| [get_HMetrics](./get_hmetrics/)() | Hämtar horisontella metriker. |
| [get_LeftSidebearings](./get_leftsidebearings/)() | Hämtar vänstra sidbäringar. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
