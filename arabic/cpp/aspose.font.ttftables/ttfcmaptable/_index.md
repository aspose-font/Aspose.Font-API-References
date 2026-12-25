---
title: "فئة Aspose::Font::TtfTables::TtfCMapTable"
linktitle: "TtfCMapTable"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::TtfTables::TtfCMapTable. تمثل جدول \\\"cmap\\\" لملف خط TTF في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class


تمثل جدول \"cmap\" لملف TTF [Font](../../aspose.font/font/)

```cpp
class TtfCMapTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [TtfCMapSubtableDescription](./ttfcmapsubtabledescription/)
## الطرق

| طريقة | الوصف |
| --- | --- |
| [FindUnicodeTable](./findunicodetable/)() | يبحث ويعيد خريطة Unicode CMap. إذا كان هناك خريطة ucs-4 CMap - يعيدها أولاً؛ وإلا - يعيد أي خريطة Unicode يمكنه العثور عليها. |
| static [get_Tag](./get_tag/)() | يحصل على علامة الجدول. |
| [GetAllSubtables](./getallsubtables/)() | يرجع جميع الجداول الفرعية من جدول CMap. |
| [GetPlatformTables](./getplatformtables/)(uint16_t, uint16_t) | يرجع جداول فرعية CMap للمعرف planformId والمعرف platformSpecificId. |
## انظر أيضًا

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
