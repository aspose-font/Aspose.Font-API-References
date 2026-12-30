---
title: "System::ReadOnlyMemory class"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font för C++"
description: "System::ReadOnlyMemory class. Representerar ett skrivskyddat minnessegment som stöds av en array i C++."
type: docs
weight: 6000
url: /sv/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Representerar ett skrivskyddat minnessegment som stöds av en array.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [get_Empty](./get_empty/)() | Hämtar en tom [ReadOnlyMemory](./) instans. |
| [get_Span](./get_span/)() const | Hämtar ett skrivskyddat intervall som representerar det aktuella minnet. |
| [Slice](./slice/)(int32_t, int32_t) const | Skapar en del av det aktuella skrivskyddade minnet. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Skapar en [ReadOnlyMemory](./)-instans från den angivna arrayen. |
| [ToString](./tostring/)() const | Konverterar den tecken‑skrivskyddade minnet till en strängrepresentation. |
| [ToString](./tostring/)() const | Konverterar det vanliga skrivskyddade minnet till en strängrepresentation. |
## Anmärkningar


Exponerar ett skrivskyddat spann över array‑regionen och stödjer skivning.
## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
