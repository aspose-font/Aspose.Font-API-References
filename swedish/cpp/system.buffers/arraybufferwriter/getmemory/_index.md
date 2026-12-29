---
title: "System::Buffers::ArrayBufferWriter::GetMemory metod"
linktitle: "GetMemory"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory metod. Returnerar ett Memory att skriva till som är minst den begärda längden (angiven av sizeHint). Om ingen sizeHint tillhandahålls (eller den är lika med 0) returneras någon icke-tom buffer i C++."
type: docs
weight: 900
url: /sv/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


Returnerar ett [Memory](../../../system/memory/) att skriva till som är minst den begärda längden (angiven av **sizeHint**). Om ingen **sizeHint** tillhandahålls (eller den är lika med 0) returneras någon icke-tom buffer.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sizeHint | int32_t | Det minsta antalet element som måste vara tillgängliga. |

### ReturnValue

Ett [Memory](../../../system/memory/) som kan skrivas till.
## Anmärkningar



Detta kommer aldrig att returnera ett tomt [Memory](../../../system/memory/).

Det finns ingen garanti för att på varandra följande anrop kommer att returnera samma buffer eller en buffer av samma storlek.

Du måste begära en ny buffer efter att ha anropat Advance för att fortsätta skriva mer data och kan inte skriva till en tidigare erhållen buffer.

## Se även

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
