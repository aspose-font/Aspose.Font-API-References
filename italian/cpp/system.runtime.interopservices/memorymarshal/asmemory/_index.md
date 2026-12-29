---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory metodo"
linktitle: "AsMemory"
second_title: "Aspose.Font per C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory metodo. Converte un ReadOnlyMemory in un Memory mutabile in C++."
type: docs
weight: 200
url: /it/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


Converte un [ReadOnlyMemory](../../../system/readonlymemory/) in un [Memory](../../../system/memory/) mutabile.

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo di elementi nel [ReadOnlyMemory](../../../system/readonlymemory/). |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | Il [ReadOnlyMemory](../../../system/readonlymemory/) da convertire. |

### ReturnValue

Un oggetto [Memory](../../../system/memory/) che rappresenta la stessa memoria del [ReadOnlyMemory](../../../system/readonlymemory/).

## Vedi anche

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
