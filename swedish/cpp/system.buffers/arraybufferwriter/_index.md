---
title: "System::Buffers::ArrayBufferWriter-klass"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayBufferWriter-klass. Representerar en heap-baserad, array-baserad utmatnings-sink som data kan skrivas till i C++."
type: docs
weight: 100
url: /sv/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Representerar en heap‑baserad, array‑baserad utmatningssink som data kan skrivas till.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element som hålls av skrivaren. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Meddelar skrivaren att **count** mängd data har skrivits till utdata-Span/Memory. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Skapar en instans av en [ArrayBufferWriter](./) som data kan skrivas till, med standardinitialkapacitet. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Skapar en instans av en [ArrayBufferWriter](./) som data kan skrivas till, med en specificerad initialkapacitet. |
| [Clear](./clear/)() | Rensar data som skrivits till den underliggande bufferten. |
| [get_Capacity](./get_capacity/)() const | Returnerar den totala mängden utrymme i den underliggande bufferten. |
| [get_FreeCapacity](./get_freecapacity/)() const | Returnerar den mängd tillgängligt utrymme som fortfarande kan skrivas till utan att tvinga den underliggande bufferten att växa. |
| [get_WrittenCount](./get_writtencount/)() const | Returnerar mängden data som hittills har skrivits till den underliggande bufferten. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Returnerar den data som hittills har skrivits till den underliggande bufferten, som ett [ReadOnlyMemory](../../system/readonlymemory/). |
| [get_WrittenSpan](./get_writtenspan/)() const | Returnerar den data som hittills har skrivits till den underliggande bufferten, som ett [ReadOnlySpan](../../system/readonlyspan/). |
| [GetMemory](./getmemory/)(int32_t) override | Returnerar ett [Memory](../../system/memory/) att skriva till som är minst den begärda längden (specificerad av **sizeHint**). Om ingen **sizeHint** tillhandahålls (eller den är lika med 0) returneras någon icke-tom buffer. |
| [GetSpan](./getspan/)(int32_t) override | Returnerar ett [Span](../../system/span/) att skriva till som är minst den begärda längden (specificerad av **sizeHint**). Om ingen **sizeHint** tillhandahålls (eller den är lika med 0) returneras någon icke-tom buffer. |
| [ResetWrittenCount](./resetwrittencount/)() | Återställer data som skrivits till den underliggande bufferten utan att nollställa dess innehåll. |

## Se även

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
