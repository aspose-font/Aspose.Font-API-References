---
title: "Class TtfStatTable"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Aspose.Font.TtfTables.TtfStatTable class. Rappresenta la Tabella STAT degli attributi di stile del font OpenType"
type: docs
weight: 1340
url: /it/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

Rappresenta la Tabella degli Attributi di Stile (STAT) del font OpenType.

```csharp
public class TtfStatTable : TtfTableBase
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Restituisce l'array degli assi di design. L'array degli assi è un array di strutture di tipo Axis Record. Specifica: il record dell'asse fornisce informazioni su un singolo asse di design. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Restituisce il numero di tabelle dei valori dell'asse. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Restituisce un array di Tabelle dei Valori dell'Asse. Spec: le Tabelle dei Valori dell'Asse forniscono dettagli riguardo a un valore di attributo di stile specifico su un asse specifico di variazione di design, o una combinazione di valori di assi di variazione di design, e la relazione di tali valori con le etichette usate come elementi nei nomi di sottogruppo. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Restituisce il numero di record dell'asse. Spec: in un font con una tabella 'fvar', questo valore deve essere maggiore o uguale al valore axisCount nella tabella 'fvar'. In tutti i font, deve essere maggiore di zero se axisValueCount è maggiore di zero. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Spec: Nome usato come fallback quando la proiezione dei nomi in un particolare modello di font produce un nome di sottogruppo contenente solo elementi elidibili. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Spec: ID nome usato come fallback quando la proiezione dei nomi in un particolare modello di font produce un nome di sottogruppo contenente solo elementi elidibili. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ottiene l'offset dall'inizio di sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Riferimento al repository della tabella TTF. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Ottiene il tag della tabella. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Aggiunge una struttura Axis Record alla tabella. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Aggiunge una struttura Axis Value Table alla tabella. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Rimuove tutti i record dell'asse dalla tabella. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Rimuove tutte le tabelle dei valori dell'asse dalla tabella. |

## Altri membri

| Nome | Descrizione |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Rappresenta la struttura Axis Record. Spec: il record dell'asse fornisce informazioni su un singolo asse di design. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | Rappresenta il record AxisValue. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Classe base per la struttura Axis Value Table. Spec: le Tabelle dei Valori dell'Asse forniscono dettagli riguardo a un valore di attributo di stile specifico su un asse specifico di variazione di design, o una combinazione di valori di assi di variazione di design, e la relazione di tali valori con le etichette usate come elementi nei nomi di sottogruppo. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Specifica i flag della tabella dei valori dell'asse |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Rappresenta il formato 1 della tabella dei valori dell'asse |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Rappresenta il formato 2 della tabella dei valori dell'asse |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Rappresenta il formato 3 della tabella dei valori dell'asse |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Rappresenta il formato 4 della tabella dei valori dell'asse |

### Vedi anche

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


