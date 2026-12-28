---
title: "Classe TtfCMapTable"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.TtfTables.TtfCMapTable. Rappresenta la tabella cmap del file di font TTF"
type: docs
weight: 1040
url: /it/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

Rappresenta la tabella "cmap" del file font TTF.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ottiene l'offset dall'inizio di sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Riferimento al repository della tabella TTF. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Ottiene il tag della tabella. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Cerca e restituisce la CMap Unicode. se esiste una CMap ucs-4 - la restituisce per prima; altrimenti - restituisce qualsiasi CMap Unicode trovata. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | Restituisce tutte le sotto-tabelle dalla tabella CMap. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | Restituisce le sotto-tabelle CMap per planformId e platformSpecificId. |

## Altri membri

| Nome | Descrizione |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | Fornisce informazioni brevi sulla sottotabella CMap. |

### Vedi anche

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


