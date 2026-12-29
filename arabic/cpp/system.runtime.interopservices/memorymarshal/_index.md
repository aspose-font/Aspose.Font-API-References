---
title: "System::Runtime::InteropServices::MemoryMarshal فئة"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font لـ C++"
description: "System::Runtime::InteropServices::MemoryMarshal فئة. يوفر تنفيذًا لتجسير الذاكرة. للتوافق مع الشيفرة المترجمة فقط، حيث لا يتم دعم أي شفرة مُدارة على جانب C++. هذا نوع ثابت بدون خدمات مثيل. يجب ألا تقوم بإنشاء أي مثيلات له بأي وسيلة في C++."
type: docs
weight: 200
url: /ar/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


يوفر تنفيذًا لتجميع الذاكرة. للتوافق مع الشيفرة المترجمة فقط، حيث لا يتم دعم الشيفرة المدارة على جانب C++. هذا نوع ثابت بدون خدمات مثيل. يجب ألا تنشئ أي حالات منه بأي وسيلة.

```cpp
class MemoryMarshal
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | يحوّل [Span](../../system/span/) من نوع بدائي واحد T إلى [Span](../../system/span/) من البايتات. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | يحوّل [ReadOnlyMemory](../../system/readonlymemory/) إلى [Memory](../../system/memory/) قابل للتعديل. |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | يحوّل [Span](../../system/span/) من نوع بدائي واحد TFrom إلى نوع بدائي آخر TTo. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | يحصل على مرجع للعنصر الأول من الـ span المحدد. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | يحصل على مرجع للعنصر الأول من الـ span للقراءة فقط المحدد. |
## انظر أيضًا

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
