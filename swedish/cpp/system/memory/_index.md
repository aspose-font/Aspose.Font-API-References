---
title: "System::Memory klass"
linktitle: "Memory"
second_title: "Aspose.Font för C++"
description: "System::Memory klass. Representerar ett muterbart minnessegment som stöds av en array i C++."
type: docs
weight: 5000
url: /sv/cpp/system/memory/
---
## Memory class


Representerar ett muterbart minnessegment som stöds av en array.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Kopierar innehållet i detta minne till destinationsminnet. |
| static [get_Empty](./get_empty/)() | Hämtar en tom [Memory](./)-instans. |
| [get_Span](./get_span/)() const | Hämtar ett spann som representerar det aktuella minnet. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | Konverterar implicit [Memory](./) till [ReadOnlyMemory](../readonlymemory/). |
| [Slice](./slice/)(int32_t, int32_t) const | Skapar en del av det aktuella minnet. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Skapar en [Memory](./)-instans från den angivna arrayen. |
| [ToString](./tostring/)() const | Konverterar teckenminnet till en strängrepresentation. |
| [ToString](./tostring/)() const | Konverterar det vanliga minnet till en strängrepresentation. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Försöker kopiera innehållet i detta minne till destinationsminnet. |
## Anmärkningar


Exponerar ett spann över arrayregionen och stödjer delning och kopiering.
## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
