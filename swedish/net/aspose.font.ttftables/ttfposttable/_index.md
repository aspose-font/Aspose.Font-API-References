---
title: "Klass TtfPostTable"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfPostTable-klass. Representerar post‑tabellen i TTF‑fontfilen."
type: docs
weight: 1320
url: /sv/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

Representerar "post"-tabellen i TTF-typsnittsfilen.

```csharp
public class TtfPostTable : TtfTableBase
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Hämtar fast format (version) för denna tabell. Föråldrad, använd egenskapen [`TableFormat`](./tableformat/). |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Indikerar att ingen PostScript‑namninformation tillhandahålls för glyferna i denna fontfil. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | Hämtar uint32 isFixedPitch. 0 om teckensnittet har proportionell avstånd, icke‑noll om teckensnittet inte har proportionell avstånd (dvs. monospaced). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Hämtar fast italicAngle. Italic‑vinkel i grader. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | Hämtar uint32 maxMemType1 Maximalt minnesanvändning när ett TrueType-typsnitt hämtas som ett Type 1-typsnitt. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | Hämtar uint32 maxMemType42 Maximalt minnesanvändning när ett TrueType-typsnitt hämtas som ett Type 42-typsnitt. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | Hämtar uint32 minMemType1 Minimalt minnesanvändning när ett TrueType-typsnitt hämtas som ett Type 1-typsnitt. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | Hämtar uint32 minMemType42 Minimalt minnesanvändning när ett TrueType-typsnitt hämtas som ett Type 42-typsnitt. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Hämtar förskjutning från början av sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Hämtar fast format(version) för denna tabell. Använd egenskaperna MajorNumber och MinorNUmber för objektet [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) i hexadecimalt format för att upptäcka vilken version som används. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referens till TTF-tabellarkiv. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | Hämtar FWord underlinePosition‑värde. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | Hämtar FWord underlineThickness‑värde. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Hämtar tabelltagg. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Hämtar array av glyfindex efter glyfnamn |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Hämtar glyfindex efter glyfnamn. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Hämtar glyfnamn efter glyfindex. |

### Se även

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


