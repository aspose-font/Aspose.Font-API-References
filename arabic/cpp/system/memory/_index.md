---
title: "System::Memory فئة"
linktitle: "Memory"
second_title: "Aspose.Font لـ C++"
description: "System::Memory فئة. تمثل مقطع ذاكرة قابل للتعديل مدعوم بمصفوفة في C++."
type: docs
weight: 5000
url: /ar/cpp/system/memory/
---
## Memory class


يمثل مقطع ذاكرة قابل للتغيير مدعومًا بمصفوفة.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | ينسخ محتويات هذه الذاكرة إلى ذاكرة الوجهة. |
| static [get_Empty](./get_empty/)() | يحصل على نسخة فارغة من [Memory](./). |
| [get_Span](./get_span/)() const | يحصل على نطاق يمثل الذاكرة الحالية. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | يقوم بتحويل [Memory](./) إلى [ReadOnlyMemory](../readonlymemory/) ضمنيًا. |
| [Slice](./slice/)(int32_t, int32_t) const | ينشئ شريحة من الذاكرة الحالية. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | ينشئ نسخة من [Memory](./) من المصفوفة المحددة. |
| [ToString](./tostring/)() const | يحوّل ذاكرة الأحرف إلى تمثيل نصي. |
| [ToString](./tostring/)() const | يحوّل الذاكرة العادية إلى تمثيل نصي. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | يحاول نسخ محتويات هذه الذاكرة إلى الذاكرة الوجهة. |
## ملاحظات


يكشف عن نطاق فوق منطقة المصفوفة ويدعم القطع والنسخ.
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
