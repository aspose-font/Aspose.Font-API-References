---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory método"
linktitle: "AsMemory"
second_title: "Aspose.Font para C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory método. Convierte un ReadOnlyMemory a Memory mutable en C++."
type: docs
weight: 200
url: /es/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


Convierte un [ReadOnlyMemory](../../../system/readonlymemory/) a [Memory](../../../system/memory/) mutable.

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos en el [ReadOnlyMemory](../../../system/readonlymemory/). |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | El [ReadOnlyMemory](../../../system/readonlymemory/) a convertir. |

### ReturnValue

Un objeto [Memory](../../../system/memory/) que representa la misma memoria que el [ReadOnlyMemory](../../../system/readonlymemory/).

## Ver también

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
