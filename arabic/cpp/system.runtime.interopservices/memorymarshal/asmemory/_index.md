---
title: "طريقة System::Runtime::InteropServices::MemoryMarshal::AsMemory"
linktitle: "AsMemory"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Runtime::InteropServices::MemoryMarshal::AsMemory. تقوم بتحويل ReadOnlyMemory إلى Memory قابل للتعديل في C++."
type: docs
weight: 200
url: /ar/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


تحويل [ReadOnlyMemory](../../../system/readonlymemory/) إلى [Memory](../../../system/memory/) قابل للتعديل.

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في [ReadOnlyMemory](../../../system/readonlymemory/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | الـ [ReadOnlyMemory](../../../system/readonlymemory/) للتحويل. |

### ReturnValue

كائن [Memory](../../../system/memory/) يمثل نفس الذاكرة مثل [ReadOnlyMemory](../../../system/readonlymemory/).

## انظر أيضًا

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
