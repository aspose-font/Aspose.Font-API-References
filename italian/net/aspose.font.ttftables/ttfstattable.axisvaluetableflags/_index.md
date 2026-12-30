---
title: "Enum TtfStatTable.AxisValueTableFlags"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Enum Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags. Specifica i flag della tabella dei valori dell'asse"
type: docs
weight: 1380
url: /it/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Specifica i flag della tabella dei valori dell'asse

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Se impostato, questa tabella dei valori dell'asse fornisce informazioni sui valori dell'asse applicabili ad altri font all'interno della stessa famiglia di font. Viene utilizzata se gli altri font sono stati rilasciati in precedenza e non includevano informazioni sui valori di qualche asse. Se versioni più recenti degli altri font includono le informazioni stesse e sono presenti, allora questa tabella viene ignorata. |
| ElidableAxisValueName | `2` | Se impostato, indica che il valore dell'asse rappresenta il valore “normale” per l'asse e può essere omesso durante la composizione delle stringhe di nome. |
| Reserved | `FFFC` | Riservato per uso futuro |

### Vedi anche

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


