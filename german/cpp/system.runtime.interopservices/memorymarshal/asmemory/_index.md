---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory Methode"
linktitle: "AsMemory"
second_title: "Aspose.Font für C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory Methode. Wandelt ein ReadOnlyMemory in ein veränderbares Memory in C++ um."
type: docs
weight: 200
url: /de/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


Wandelt ein [ReadOnlyMemory](../../../system/readonlymemory/) in ein veränderbares [Memory](../../../system/memory/) um.

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Elemente im [ReadOnlyMemory](../../../system/readonlymemory/). |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | Das [ReadOnlyMemory](../../../system/readonlymemory/) zum Umwandeln. |

### ReturnValue

Ein [Memory](../../../system/memory/)-Objekt, das denselben Speicher wie das [ReadOnlyMemory](../../../system/readonlymemory/) darstellt.

## Siehe auch

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
