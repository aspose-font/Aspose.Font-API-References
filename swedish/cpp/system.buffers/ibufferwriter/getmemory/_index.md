---
title: "System::Buffers::IBufferWriter::GetMemory metod"
linktitle: "GetMemory"
second_title: "Aspose.Font för C++"
description: "System::Buffers::IBufferWriter::GetMemory metod. Returnerar ett Memory som kan skrivas till, och som garanteras ha minst sizeHint element i C++."
type: docs
weight: 200
url: /sv/cpp/system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory method


Returnerar ett [Memory](../../../system/memory/) som kan skrivas till, och som garanteras ha minst **sizeHint** element.

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sizeHint | int32_t | Det minsta antalet element som måste vara tillgängliga. |

### ReturnValue

Ett [Memory](../../../system/memory/) som kan skrivas till.

## Se även

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
