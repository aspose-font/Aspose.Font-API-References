---
title: "Aspose::Font::TtfTables::TtfHmtxTable::get_AdditionalAdvanceWidth metod"
linktitle: "get_AdditionalAdvanceWidth"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfHmtxTable::get_AdditionalAdvanceWidth metod. I hmtx‑tabellen kan det finnas fall där det totala antalet glyfer inte är lika med hhea.numberOfHMetrics. För dessa fall innehåller hmtx‑tabellen en extra array ''leftSideBearing'' som motsvarar egenskapen LeftSidebearings. Men glyfer med index från hhea.numOfLongHorMetrics till maxp.numGlyphs har också bredd. Och dessa bredder enligt specifikationen för hmtx‑tabellen har följande värden: \"Here the advanceWidth is assumed to be the same as the advanceWidth for the last entry above\" i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.ttftables/ttfhmtxtable/get_additionaladvancewidth/
---
## TtfHmtxTable::get_AdditionalAdvanceWidth method


I hmtx-tabellen kan det finnas fall då det totala antalet glyfer inte är lika med hhea.numberOfHMetrics. I sådana fall innehåller hmtx-tabellen en extra array 'leftSideBearing' som motsvarar egenskapen [LeftSidebearings](../). Men glyfer med index från hhea.numOfLongHorMetrics till maxp.numGlyphs har också breddvärden. Och dessa breddvärden, i enlighet med specifikationen för hmtx-tabellen, har följande värde: "Här antas advanceWidth vara samma som advanceWidth för det sista elementet ovan".

```cpp
uint16_t Aspose::Font::TtfTables::TtfHmtxTable::get_AdditionalAdvanceWidth()
```

## Se även

* Class [TtfHmtxTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
