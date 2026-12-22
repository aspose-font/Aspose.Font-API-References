---
title: "System::ReadOnlyMemory فئة"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font لـ C++"
description: "System::ReadOnlyMemory فئة. تمثل مقطع ذاكرة للقراءة فقط مدعومًا بمصفوفة في C++."
type: docs
weight: 6000
url: /ar/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


يمثل مقطع ذاكرة للقراءة فقط مدعومًا بمصفوفة.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [get_Empty](./get_empty/)() | يحصل على نسخة فارغة من [ReadOnlyMemory](./). |
| [get_Span](./get_span/)() const | يحصل على نطاق للقراءة فقط يمثل الذاكرة الحالية. |
| [Slice](./slice/)(int32_t, int32_t) const | ينشئ شريحة من الذاكرة للقراءة فقط الحالية. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | ينشئ نسخة من [ReadOnlyMemory](./) من المصفوفة المحددة. |
| [ToString](./tostring/)() const | يحوّل ذاكرة القراءة فقط الخاصة بالحرف إلى تمثيل نصي. |
| [ToString](./tostring/)() const | يحوّل ذاكرة القراءة فقط العادية إلى تمثيل نصي. |
## ملاحظات


يكشف عن نطاق للقراءة فقط فوق منطقة المصفوفة ويدعم التقسيم.
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
