---
title: "طريقة System::Runtime::InteropServices::MemoryMarshal::AsBytes"
linktitle: "AsBytes"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Runtime::InteropServices::MemoryMarshal::AsBytes. يحول Span من نوع بدائي واحد T إلى Span من البايتات في C++."
type: docs
weight: 100
url: /ar/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


يحول [Span](../../../system/span/) من نوع بدائي واحد T إلى [Span](../../../system/span/) من البايتات.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في النطاق. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| span | const Span\<T\>\& | النطاق للتحويل. |

### ReturnValue

مجموعة من البايتات تمثل نفس الذاكرة مثل المجموعة الأصلية.

## انظر أيضًا

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
