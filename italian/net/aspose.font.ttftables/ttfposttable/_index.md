---
title: "Classe TtfPostTable"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Aspose.Font.TtfTables.TtfPostTable classe. Rappresenta la tabella post del file di font TTF."
type: docs
weight: 1320
url: /it/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

Rappresenta la tabella "post" del file di font TTF.

```csharp
public class TtfPostTable : TtfTableBase
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Ottiene il formato fisso (versione) di questa tabella. Obsoleto, usare la proprietà [`TableFormat`](./tableformat/). |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Indica che non è fornita alcuna informazione sul nome PostScript per i glifi in questo file di font. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | Ottiene uint32 isFixedPitch. 0 se il font è a spaziatura proporzionale, non zero se il font non è a spaziatura proporzionale (cioè monospazio). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Ottiene l'italicAngle fisso. Angolo italic in gradi. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | Ottiene uint32 maxMemType1 Utilizzo massimo della memoria quando un font TrueType viene scaricato come font Type 1. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | Ottiene uint32 maxMemType42 Utilizzo massimo della memoria quando un font TrueType viene scaricato come font Type 42. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | Ottiene uint32 minMemType1 Utilizzo minimo della memoria quando un font TrueType viene scaricato come font Type 1. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | Ottiene uint32 minMemType42 Utilizzo minimo della memoria quando un font TrueType viene scaricato come font Type 42. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ottiene l'offset dall'inizio di sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Ottiene formato fisso (versione) di questa tabella. Usa le proprietà MajorNumber e MinorNUmber dell'oggetto [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) in notazione esadecimale per rilevare la versione utilizzata. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Riferimento al repository della tabella TTF. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | Ottiene valore FWord underlinePosition. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | Ottiene valore FWord underlineThickness. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Ottiene il tag della tabella. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Ottiene array di indici dei glifi per nome glifo |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Ottiene indice del glifo per nome glifo. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Ottiene nome del glifo per indice del glifo. |

### Vedi anche

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


