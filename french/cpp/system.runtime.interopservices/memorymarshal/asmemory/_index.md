---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory méthode"
linktitle: "AsMemory"
second_title: "Aspose.Font pour C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory méthode. Convertit un ReadOnlyMemory en Memory mutable en C++."
type: docs
weight: 200
url: /fr/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


Convertit un [ReadOnlyMemory](../../../system/readonlymemory/) en [Memory](../../../system/memory/) mutable.

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments dans le [ReadOnlyMemory](../../../system/readonlymemory/). |

| Paramètre | Type | Description |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | Le [ReadOnlyMemory](../../../system/readonlymemory/) à convertir. |

### ReturnValue

Un objet [Memory](../../../system/memory/) qui représente la même mémoire que le [ReadOnlyMemory](../../../system/readonlymemory/).

## Voir aussi

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
