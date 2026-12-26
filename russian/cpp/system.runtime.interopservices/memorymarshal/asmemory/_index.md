---
title: "Метод System::Runtime::InteropServices::MemoryMarshal::AsMemory"
linktitle: "AsMemory"
second_title: "Aspose.Font для C++"
description: "Метод System::Runtime::InteropServices::MemoryMarshal::AsMemory. Преобразует ReadOnlyMemory в изменяемый Memory в C++."
type: docs
weight: 200
url: /ru/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


Преобразует [ReadOnlyMemory](../../../system/readonlymemory/) в изменяемый [Memory](../../../system/memory/).

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в [ReadOnlyMemory](../../../system/readonlymemory/). |

| Параметр | Тип | Описание |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | [ReadOnlyMemory](../../../system/readonlymemory/) для преобразования. |

### ReturnValue

[Memory](../../../system/memory/) объект, представляющий ту же память, что и [ReadOnlyMemory](../../../system/readonlymemory/).

## См. также

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
