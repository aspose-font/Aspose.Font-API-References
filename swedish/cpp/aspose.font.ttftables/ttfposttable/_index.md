---
title: "Aspose::Font::TtfTables::TtfPostTable klass"
linktitle: "TtfPostTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfPostTable klass. Representerar \"post\"-tabellen i TTF-fontfilen i C++."
type: docs
weight: 1500
url: /sv/cpp/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class


Representerar "post"-tabellen i TTF-[Font](../../aspose.font/font/)-filen.

```cpp
class TtfPostTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Format](./get_format/)() | Hämtar fast format (version) för denna tabell. Föråldrad, använd egenskapen [TableFormat](../). |
| [get_HasNoPostScriptNames](./get_hasnopostscriptnames/)() | Indikerar att ingen PostScript-namninformation tillhandahålls för glyferna i denna fontfil. |
| [get_IsFixedPitch](./get_isfixedpitch/)() | Hämtar uint32 isFixedPitch. 0 om teckensnittet är proportionellt avstånd, icke-noll om teckensnittet inte är proportionellt avstånd (dvs. monospaced). |
| [get_ItalicAngle](./get_italicangle/)() | Hämtar fast italicAngle (kursiv vinkel) i grader. |
| [get_MaxMemType1](./get_maxmemtype1/)() | Hämtar uint32 maxMemType1 Maximal minnesanvändning när ett TrueType-typsnitt laddas ner som en Type 1 [Font](../../aspose.font/font/). |
| [get_MaxMemType42](./get_maxmemtype42/)() | Hämtar uint32 maxMemType42 Maximal minnesanvändning när ett TrueType-typsnitt laddas ner som en Type 42 [Font](../../aspose.font/font/). |
| [get_MinMemType1](./get_minmemtype1/)() | Hämtar uint32 minMemType1 Minimal minnesanvändning när ett TrueType-typsnitt laddas ner som en Type 1 [Font](../../aspose.font/font/). |
| [get_MinMemType42](./get_minmemtype42/)() | Hämtar uint32 minMemType42 Minimal minnesanvändning när ett TrueType-typsnitt laddas ner som en Type 42 [Font](../../aspose.font/font/). |
| [get_TableFormat](./get_tableformat/)() | Hämtar fast format(version) för denna tabell. Använd egenskaperna MajorNumber och MinorNUmber för objektet [Version16Dot16](../) i hexadecimal notation för att identifiera den använda versionen. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
| [get_UnderlinePosition](./get_underlineposition/)() | Hämtar FWord underlinePosition‑värdet. |
| [get_UnderlineThickness](./get_underlinethickness/)() | Hämtar FWord underlineThickness‑värdet. |
| [GetAllGlyphIndexesForGlyphName](./getallglyphindexesforglyphname/)(const System::String\&) | Hämtar en array av glyfindex efter glyfnamn. |
| [GetGlyphIndex](./getglyphindex/)(const System::String\&) | Hämtar glyfindex efter glyfnamn. |
| [GetGlyphName](./getglyphname/)(uint32_t) | Hämtar glyfnamn efter glyfindex. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
