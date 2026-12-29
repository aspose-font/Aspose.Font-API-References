---
title: "System::Buffers::MemoryManager-klass"
linktitle: "MemoryManager"
second_title: "Aspose.Font för C++"
description: "System::Buffers::MemoryManager-klass. Tillhandahåller en abstraktion för hantering av minnesblock i C++."
type: docs
weight: 600
url: /sv/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Tillhandahåller en abstraktion för hantering av minnesblock.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element i minnet. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Dispose](./dispose/)() override | Avyttrar minneshanteraren och frigör alla resurser den håller. |
| virtual [get_Memory](./get_memory/)() | Returnerar en [Memory<T>](../../system/memory/). |
| virtual [GetSpan](./getspan/)() | Returnerar ett span som omsluter det underliggande minnet. |
| virtual [Pin](./pin/)(int32_t) | Returnerar ett handtag till minnet som har fästs så att dess adress kan tas. |
| virtual [Unpin](./unpin/)() | Indikerar att minnet kan flyttas igen; avfäster tidigare fäst minne. |

## Se även

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
