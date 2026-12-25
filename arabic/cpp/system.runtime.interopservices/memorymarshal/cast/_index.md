---
title: "طريقة System::Runtime::InteropServices::MemoryMarshal::Cast"
linktitle: "Cast"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Runtime::InteropServices::MemoryMarshal::Cast. تقوم بتحويل Span من نوع بدائي واحد TFrom إلى نوع بدائي آخر TTo في C++."
type: docs
weight: 300
url: /ar/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


تحويل [Span](../../../system/span/) من نوع بدائي واحد TFrom إلى نوع بدائي آخر TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| معامل | الوصف |
| --- | --- |
| TFrom | نوع المصدر للـ span. |
| TTo | نوع الهدف للـ span. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | النطاق للتحويل. |

### ReturnValue

مجموعة من النوع الهدف.

## انظر أيضًا

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
