---
title: "تعداد Aspose::Font::TtfTables::TtfStatTable::AxisValueTableFlags enum"
linktitle: "AxisValueTableFlags"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::TtfTables::TtfStatTable::AxisValueTableFlags enum. يحدد أعلام جدول قيم المحور في C++."
type: docs
weight: 1200
url: /ar/cpp/aspose.font.ttftables/ttfstattable/axisvaluetableflags/
---
## AxisValueTableFlags enum


يحدد أعلام جدول قيم المحور.

```cpp
enum class AxisValueTableFlags : uint16_t
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| OlderSiblingFontAttribute | n/a | إذا تم تعيينه، يوفر جدول قيم المحور هذا معلومات قيم المحور التي تنطبق على خطوط أخرى ضمن نفس عائلة الخط. يُستخدم هذا إذا تم إصدار الخطوط الأخرى في وقت سابق ولم تتضمن معلومات عن قيم لبعض المحاور. إذا تضمنت الإصدارات الأحدث من الخطوط الأخرى المعلومات نفسها وكانت موجودة، يتم تجاهل هذا الجدول. |
| ElidableAxisValueName | n/a | إذا تم تعيينه، فإنه يشير إلى أن قيمة المحور تمثل القيمة “العادية” للمحور ويمكن حذفها عند تكوين سلاسل الأسماء. |
| Reserved | n/a | محجوز للاستخدام المستقبلي. |

## انظر أيضًا

* Class [TtfStatTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
