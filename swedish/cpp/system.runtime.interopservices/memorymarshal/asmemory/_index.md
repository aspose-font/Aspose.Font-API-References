---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory metod"
linktitle: "AsMemory"
second_title: "Aspose.Font för C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory metod. Kastar ett ReadOnlyMemory till ett muterbart Memory i C++."
type: docs
weight: 200
url: /sv/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


Kastar ett [ReadOnlyMemory](../../../system/readonlymemory/) till ett muterbart [Memory](../../../system/memory/).

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element i [ReadOnlyMemory](../../../system/readonlymemory/). |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | Det [ReadOnlyMemory](../../../system/readonlymemory/) att kasta. |

### ReturnValue

Ett [Memory](../../../system/memory/) objekt som representerar samma minne som [ReadOnlyMemory](../../../system/readonlymemory/).

## Se även

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
