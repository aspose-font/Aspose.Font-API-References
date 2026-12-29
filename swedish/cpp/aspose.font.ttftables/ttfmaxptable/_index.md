---
title: "Aspose::Font::TtfTables::TtfMaxpTable klass"
linktitle: "TtfMaxpTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfMaxpTable klass. Representerar \"maxp\"-tabellen i TTF‑fontfilen i C++."
type: docs
weight: 1200
url: /sv/cpp/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class


Representerar "maxp"-tabellen i TTF‑[Font](../../aspose.font/font/)‑filen.

```cpp
class TtfMaxpTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_MaxComponentContours](./get_maxcomponentcontours/)() const | Hämtar uint16 maxComponentContours konturer i sammansatt glyf. |
| [get_MaxComponentDepth](./get_maxcomponentdepth/)() const | Hämtar uint16 maxComponentDepth nivåer av rekursion, sätt till 0 om teckensnittet bara har enkla glyfer. |
| [get_MaxComponentElements](./get_maxcomponentelements/)() const | Hämtar uint16 maxComponentElements antal glyfer som refereras på toppnivå. |
| [get_MaxComponentPoints](./get_maxcomponentpoints/)() const | Hämtar uint16 maxComponentPoints punkter i sammansatt glyf. |
| [get_MaxContours](./get_maxcontours/)() const | Hämtar uint16 maxContours konturer i icke‑sammansatt glyf. |
| [get_MaxFunctionDefs](./get_maxfunctiondefs/)() const | Hämtar uint16 maxFunctionDefs antal FDEF‑er. |
| [get_MaxInstructionDefs](./get_maxinstructiondefs/)() const | Hämtar uint16 maxInstructionDefs antal IDEF‑er. |
| [get_MaxPoints](./get_maxpoints/)() const | Hämtar uint16 maxPoints punkter i icke‑sammansatt glyf. |
| [get_MaxSizeOfInstructions](./get_maxsizeofinstructions/)() const | Hämtar uint16 maxSizeOfInstructions byteantal för glyfinstruktioner. |
| [get_MaxStackElements](./get_maxstackelements/)() const | Hämtar uint16 maxStackElements maximal stackdjup. |
| [get_MaxStorage](./get_maxstorage/)() const | Hämtar uint16 maxStorage antal lagringsområdes‑platser. |
| [get_MaxTwilightPoints](./get_maxtwilightpoints/)() const | Hämtar uint16 maxTwilightPoints punkter som används i Twilight Zone (Z0). |
| [get_MaxZones](./get_maxzones/)() const | Hämtar uint16 maxZones satt till 2. |
| [get_NumGlyphs](./get_numglyphs/)() const | Hämtar uint16 numGlyphs antalet glyfer i [Font](../../aspose.font/font/). |
| [get_TableVersion](./get_tableversion/)() const | Hämtar formatversion. Använd egenskaperna MajorNumber och MinorNUmber i objektet [Version16Dot16](../) i hexadecimal notation för att upptäcka vilken version som används. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
| [get_Version](./get_version/)() const | Hämtar fast version 0x00010000 om (version 1.0). Föråldrad, använd egenskapen [TableVersion](../) istället. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
