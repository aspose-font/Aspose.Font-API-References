---
title: "Enum TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags Enum. Flags, die das gewünschte Rasterizerverhalten beschreiben."
type: docs
weight: 1110
url: /de/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

Flags, die das gewünschte Rasterizerverhalten beschreiben.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| neither | `0` | Optional für sehr große Größen, typischerweise ppem&gt;2048 |
| GASP_GRIDFIT | `1` | Verwenden Sie Gridfitting |
| GASP_DOGRAY | `2` | Verwenden Sie Graustufen-Rendering |
| GASP_SYMMETRIC_GRIDFIT | `4` | Verwenden Sie Gridfitting mit ClearType-symmetrischer Glättung. Nur unterstützt in Version 1 'gasp' |
| GASP_SYMMETRIC_SMOOTHING | `8` | Verwenden Sie Glättung entlang mehrerer Achsen mit ClearType®. Nur unterstützt in Version 1 'gasp' |
| Reserved | `FFF0` | Reservierte Flags — auf 0 gesetzt |

### Siehe auch

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


