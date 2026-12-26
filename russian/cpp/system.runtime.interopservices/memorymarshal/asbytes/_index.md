---
title: "Метод System::Runtime::InteropServices::MemoryMarshal::AsBytes"
linktitle: "AsBytes"
second_title: "Aspose.Font для C++"
description: "Метод System::Runtime::InteropServices::MemoryMarshal::AsBytes. Преобразует Span одного примитивного типа T в Span байтов в C++."
type: docs
weight: 100
url: /ru/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


Преобразует [Span](../../../system/span/) одного примитивного типа T в [Span](../../../system/span/) байтов.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в span. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| span | const Span\<T\>\& | Span для преобразования. |

### ReturnValue

Span байтов, представляющий ту же память, что и исходный Span.

## См. также

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
