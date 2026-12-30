---
title: "Enum TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags enum. İstenen rasterleştirici davranışını tanımlayan bayraklar."
type: docs
weight: 1110
url: /tr/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

İstenen rasterleştirici davranışını tanımlayan bayraklar.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| neither | `0` | Genellikle ppem&gt;2048 olan çok büyük boyutlar için isteğe bağlıdır. |
| GASP_GRIDFIT | `1` | Izgara uyumunu kullan. |
| GASP_DOGRAY | `2` | Gri tonlamalı renderlemeyi kullan. |
| GASP_SYMMETRIC_GRIDFIT | `4` | ClearType simetrik yumuşatma ile ızgara uyumunu kullan. Yalnızca sürüm 1 'gasp' içinde desteklenir. |
| GASP_SYMMETRIC_SMOOTHING | `8` | ClearType® ile birden çok eksende yumuşatmayı kullan. Yalnızca sürüm 1 'gasp' içinde desteklenir. |
| Reserved | `FFF0` | Ayrılmış bayraklar — 0 olarak ayarlanır. |

### Ayrıca Bakınız

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


