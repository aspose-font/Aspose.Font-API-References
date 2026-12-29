---
title: "التعداد TtfStatTable.AxisValueTableFlags"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "التعداد Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags. يحدد أعلام جدول قيمة المحور"
type: docs
weight: 1380
url: /ar/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

يحدد أعلام جدول قيمة المحور

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | إذا تم ضبطه، فإن جدول قيمة المحور هذا يوفر معلومات قيمة المحور التي تنطبق على خطوط أخرى ضمن نفس عائلة الخط. يُستخدم هذا إذا تم إصدار الخطوط الأخرى في وقت سابق ولم تتضمن معلومات حول قيم بعض المحاور. إذا تضمنت الإصدارات الأحدث من الخطوط الأخرى المعلومات نفسها وكانت موجودة، يتم تجاهل هذا الجدول. |
| ElidableAxisValueName | `2` | إذا تم ضبطه، فإنه يشير إلى أن قيمة المحور تمثل القيمة “العادية” للمحور ويمكن حذفها عند تكوين سلاسل الأسماء. |
| Reserved | `FFFC` | محجوز للاستخدام المستقبلي |

### انظر أيضًا

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


