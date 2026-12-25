---
title: "Classe System::Runtime::InteropServices::MemoryMarshal"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font per C++"
description: "Classe System::Runtime::InteropServices::MemoryMarshal. Fornisce l'implementazione del marshalling della memoria. Solo per compatibilità con il codice tradotto, poiché nessun codice gestito è supportato sul lato C++. Si tratta di un tipo statico senza servizi di istanza. Non dovresti mai creare istanze di questa classe in alcun modo in C++."
type: docs
weight: 200
url: /it/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Fornisce l'implementazione del marshalling della memoria. Solo per compatibilità con il codice tradotto, poiché sul lato C++ non è supportato alcun codice gestito. Questo è un tipo statico senza servizi di istanza. Non dovresti mai creare istanze di esso in alcun modo.

```cpp
class MemoryMarshal
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Esegue il cast di un [Span](../../system/span/) di un tipo primitivo T a un [Span](../../system/span/) di byte. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | Esegue il cast di un [ReadOnlyMemory](../../system/readonlymemory/) a un [Memory](../../system/memory/) mutabile. |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Esegue il cast di un [Span](../../system/span/) di un tipo primitivo TFrom a un altro tipo primitivo TTo. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Ottiene un riferimento al primo elemento dello span specificato. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Ottiene un riferimento al primo elemento dello span di sola lettura specificato. |
## Vedi anche

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
