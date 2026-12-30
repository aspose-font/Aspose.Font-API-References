---
title: "System::Buffers::ArrayBufferWriter::GetSpan metod"
linktitle: "GetSpan"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan metod. Returnerar ett Span att skriva till som är minst den begärda längden (angiven av sizeHint). Om ingen sizeHint tillhandahålls (eller den är lika med 0) returneras någon icke-tom buffer i C++."
type: docs
weight: 1000
url: /sv/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


Returnerar ett [Span](../../../system/span/) att skriva till som är minst den begärda längden (angiven av **sizeHint**). Om ingen **sizeHint** tillhandahålls (eller den är lika med 0) returneras någon icke-tom buffer.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sizeHint | int32_t | Det minsta antalet element som måste vara tillgängliga. |

### ReturnValue

Ett [Span](../../../system/span/) som kan skrivas till.
## Anmärkningar



Detta kommer aldrig att returnera ett tomt [Span](../../../system/span/).

Det finns ingen garanti för att på varandra följande anrop kommer att returnera samma buffer eller en buffer av samma storlek.

Du måste begära en ny buffer efter att ha anropat Advance för att fortsätta skriva mer data och kan inte skriva till en tidigare erhållen buffer.

## Se även

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
