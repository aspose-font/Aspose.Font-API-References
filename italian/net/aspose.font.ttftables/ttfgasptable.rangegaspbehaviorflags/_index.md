---
title: "Enum TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Enum Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags. Flag che descrivono il comportamento desiderato del rasterizzatore."
type: docs
weight: 1110
url: /it/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

Flag che descrivono il comportamento desiderato del rasterizzatore.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| neither | `0` | Opzionale per dimensioni molto grandi, tipicamente ppem&gt;2048 |
| GASP_GRIDFIT | `1` | Usa gridfitting |
| GASP_DOGRAY | `2` | Usa rendering in scala di grigi |
| GASP_SYMMETRIC_GRIDFIT | `4` | Usa gridfitting con smussatura simmetrica ClearType Solo supportato nella versione 1 'gasp' |
| GASP_SYMMETRIC_SMOOTHING | `8` | Usa smussatura lungo più assi con ClearType® Solo supportato nella versione 1 'gasp' |
| Reserved | `FFF0` | Flag riservati — impostati a 0 |

### Vedi anche

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


