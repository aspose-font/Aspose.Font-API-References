---
title: "التعداد TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "التعداد Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags. العلامات التي تصف سلوك rasterizer المطلوب."
type: docs
weight: 1110
url: /ar/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

العلامات التي تصف سلوك rasterizer المطلوب.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| neither | `0` | اختياري للأحجام الكبيرة جدًا، عادةً ppem&gt;2048 |
| GASP_GRIDFIT | `1` | استخدام gridfitting |
| GASP_DOGRAY | `2` | استخدام grayscale rendering |
| GASP_SYMMETRIC_GRIDFIT | `4` | استخدام gridfitting مع تمهيد متماثل ClearType. يدعم فقط في الإصدار 1 'gasp' |
| GASP_SYMMETRIC_SMOOTHING | `8` | استخدام تمهيد على محاور متعددة مع ClearType®. يدعم فقط في الإصدار 1 'gasp' |
| Reserved | `FFF0` | العلامات المحجوزة — تعيين إلى 0 |

### انظر أيضًا

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


