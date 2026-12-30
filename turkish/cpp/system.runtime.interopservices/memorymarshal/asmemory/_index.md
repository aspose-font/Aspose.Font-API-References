---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory method"
linktitle: "AsMemory"
second_title: "Aspose.Font C++ için"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory yöntemi. ReadOnlyMemory'i C++'ta değiştirilebilir Memory'e dönüştürür."
type: docs
weight: 200
url: /tr/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


[ReadOnlyMemory](../../../system/readonlymemory/)i değiştirilebilir [Memory](../../../system/memory/)e dönüştürür.

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Parametre | Açıklama |
| --- | --- |
| T | [ReadOnlyMemory](../../../system/readonlymemory/) içindeki öğelerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | Dönüştürülecek [ReadOnlyMemory](../../../system/readonlymemory/). |

### ReturnValue

[ReadOnlyMemory](../../../system/readonlymemory/) ile aynı belleği temsil eden bir [Memory](../../../system/memory/) nesnesi.

## Ayrıca Bakınız

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
