---
title: "System::Runtime::InteropServices::MemoryMarshal klass"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font för C++"
description: "System::Runtime::InteropServices::MemoryMarshal klass. Tillhandahåller implementering av minnesmarshalling. Endast för kompatibilitet med översatt kod, eftersom ingen hanterad kod stöds på C++-sidan. Detta är en statisk typ utan instans‑tjänster. Du bör aldrig skapa instanser av den på något sätt i C++."
type: docs
weight: 200
url: /sv/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Tillhandahåller minnesmarshaling-implementation. Endast för kompatibilitet med översatt kod, eftersom ingen hanterad kod stöds på C++-sidan. Detta är en statisk typ utan instansservice. Du bör aldrig skapa instanser av den på något sätt.

```cpp
class MemoryMarshal
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Omvandlar en [Span](../../system/span/) av en primitiv typ T till en [Span](../../system/span/) av byte. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | Omvandlar ett [ReadOnlyMemory](../../system/readonlymemory/) till ett muterbart [Memory](../../system/memory/). |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Omvandlar en [Span](../../system/span/) av en primitiv typ TFrom till en annan primitiv typ TTo. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Hämtar en referens till det första elementet i den angivna spannen. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Hämtar en referens till det första elementet i den angivna skrivskyddade spannen. |
## Se även

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
