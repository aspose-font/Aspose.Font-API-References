---
title: "Метод System::Runtime::InteropServices::MemoryMarshal::Cast"
linktitle: "Cast"
second_title: "Aspose.Font для C++"
description: "Метод System::Runtime::InteropServices::MemoryMarshal::Cast. Преобразует Span одного примитивного типа TFrom в другой примитивный тип TTo в C++."
type: docs
weight: 300
url: /ru/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Преобразует [Span](../../../system/span/) одного примитивного типа TFrom в другой примитивный тип TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Параметр | Описание |
| --- | --- |
| TFrom | Исходный тип Span. |
| TTo | Целевой тип Span. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | Span для преобразования. |

### ReturnValue

Span целевого типа.

## См. также

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
