---
title: "Enum TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags-enum. Flaggor som beskriver önskat rasteriseringsbeteende"
type: docs
weight: 1110
url: /sv/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

Flaggor som beskriver önskat rasteriseringsbeteende.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| neither | `0` | Valfritt för mycket stora storlekar, vanligtvis ppem&gt;2048 |
| GASP_GRIDFIT | `1` | Använd gridfitting |
| GASP_DOGRAY | `2` | Använd gråskalegenerering |
| GASP_SYMMETRIC_GRIDFIT | `4` | Använd gridfitting med ClearType symmetrisk utjämning Endast stödjs i version 1 'gasp' |
| GASP_SYMMETRIC_SMOOTHING | `8` | Använd utjämning längs flera axlar med ClearType® Endast stödjs i version 1 'gasp' |
| Reserved | `FFF0` | Reserverade flaggor — sätt till 0 |

### Se även

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


