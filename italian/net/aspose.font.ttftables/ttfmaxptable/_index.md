---
title: "Classe TtfMaxpTable"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.TtfTables.TtfMaxpTable. Rappresenta la tabella maxp del file di font TTF."
type: docs
weight: 1210
url: /it/net/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class

Rappresenta la tabella "maxp" del file di font TTF.

```csharp
public class TtfMaxpTable : TtfTableBase
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [MaxComponentContours](../../aspose.font.ttftables/ttfmaxptable/maxcomponentcontours/) { get; } | Ottiene uint16 maxComponentContours contorni nei glifi composti. |
| [MaxComponentDepth](../../aspose.font.ttftables/ttfmaxptable/maxcomponentdepth/) { get; } | Ottiene uint16 maxComponentDepth livelli di ricorsione, impostato a 0 se il font ha solo glifi semplici. |
| [MaxComponentElements](../../aspose.font.ttftables/ttfmaxptable/maxcomponentelements/) { get; } | Ottiene uint16 maxComponentElements numero di glifi referenziati al livello superiore. |
| [MaxComponentPoints](../../aspose.font.ttftables/ttfmaxptable/maxcomponentpoints/) { get; } | Ottiene i punti uint16 maxComponentPoints in un glifo composto. |
| [MaxContours](../../aspose.font.ttftables/ttfmaxptable/maxcontours/) { get; } | Ottiene uint16 maxContours contorni in un glifo non composto. |
| [MaxFunctionDefs](../../aspose.font.ttftables/ttfmaxptable/maxfunctiondefs/) { get; } | Ottiene uint16 maxFunctionDefs numero di FDEF. |
| [MaxInstructionDefs](../../aspose.font.ttftables/ttfmaxptable/maxinstructiondefs/) { get; } | Ottiene uint16 maxInstructionDefs numero di IDEF. |
| [MaxPoints](../../aspose.font.ttftables/ttfmaxptable/maxpoints/) { get; } | Ottiene uint16 maxPoints punti in un glifo non composto. |
| [MaxSizeOfInstructions](../../aspose.font.ttftables/ttfmaxptable/maxsizeofinstructions/) { get; } | Ottiene uint16 maxSizeOfInstructions conteggio byte per le istruzioni del glifo. |
| [MaxStackElements](../../aspose.font.ttftables/ttfmaxptable/maxstackelements/) { get; } | Ottiene uint16 maxStackElements profondità massima dello stack. |
| [MaxStorage](../../aspose.font.ttftables/ttfmaxptable/maxstorage/) { get; } | Ottiene uint16 maxStorage numero di posizioni dell'Area di Memorizzazione. |
| [MaxTwilightPoints](../../aspose.font.ttftables/ttfmaxptable/maxtwilightpoints/) { get; } | Ottiene uint16 maxTwilightPoints punti usati nella Twilight Zone (Z0). |
| [MaxZones](../../aspose.font.ttftables/ttfmaxptable/maxzones/) { get; } | Ottiene uint16 maxZones impostato a 2. |
| [NumGlyphs](../../aspose.font.ttftables/ttfmaxptable/numglyphs/) { get; } | Ottiene uint16 numGlyphs il numero di glifi nel Font. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ottiene l'offset dall'inizio di sfnt. |
| [TableVersion](../../aspose.font.ttftables/ttfmaxptable/tableversion/) { get; } | Ottiene la versione del formato. Usa le proprietà MajorNumber e MinorNUmber dell'oggetto [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) in notazione esadecimale per rilevare la versione utilizzata. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Riferimento al repository della tabella TTF. |
| [Version](../../aspose.font.ttftables/ttfmaxptable/version/) { get; } | Ottiene la versione fissa 0x00010000 se (versione 1.0). Obsoleta, usa la proprietà [`TableVersion`](./tableversion/) invece. |
| static [Tag](../../aspose.font.ttftables/ttfmaxptable/tag/) { get; } | Ottiene il tag della tabella. |

### Vedi anche

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


