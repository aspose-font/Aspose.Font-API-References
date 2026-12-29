---
title: "classe System::Buffers::ArrayBufferWriter"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font per C++"
description: "classe System::Buffers::ArrayBufferWriter. Rappresenta un sink di output basato su heap e su array in cui è possibile scrivere dati in C++."
type: docs
weight: 100
url: /it/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Rappresenta un sink di output basato su heap e su array, nel quale è possibile scrivere dati.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo degli elementi contenuti dallo scrittore. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Notifica allo scrittore che è stata scritta una quantità di dati pari a **count** nello Span/Memory di output. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Crea un'istanza di un [ArrayBufferWriter](./), in cui è possibile scrivere dati, con la capacità iniziale predefinita. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Crea un'istanza di un [ArrayBufferWriter](./), in cui è possibile scrivere dati, con una capacità iniziale specificata. |
| [Clear](./clear/)() | Cancella i dati scritti nel buffer sottostante. |
| [get_Capacity](./get_capacity/)() const | Restituisce la quantità totale di spazio nel buffer sottostante. |
| [get_FreeCapacity](./get_freecapacity/)() const | Restituisce la quantità di spazio disponibile che può ancora essere scritto senza forzare l'espansione del buffer sottostante. |
| [get_WrittenCount](./get_writtencount/)() const | Restituisce la quantità di dati scritti finora nel buffer sottostante. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Restituisce i dati scritti finora nel buffer sottostante, come un [ReadOnlyMemory](../../system/readonlymemory/). |
| [get_WrittenSpan](./get_writtenspan/)() const | Restituisce i dati scritti finora nel buffer sottostante, come un [ReadOnlySpan](../../system/readonlyspan/). |
| [GetMemory](./getmemory/)(int32_t) override | Restituisce un [Memory](../../system/memory/) su cui scrivere che ha almeno la lunghezza richiesta (specificata da **sizeHint**). Se non viene fornito alcun **sizeHint** (o è uguale a 0), viene restituito un buffer non vuoto. |
| [GetSpan](./getspan/)(int32_t) override | Restituisce un [Span](../../system/span/) su cui scrivere che ha almeno la lunghezza richiesta (specificata da **sizeHint**). Se non viene fornito alcun **sizeHint** (o è uguale a 0), viene restituito un buffer non vuoto. |
| [ResetWrittenCount](./resetwrittencount/)() | Reimposta i dati scritti nel buffer sottostante senza azzerare il suo contenuto. |

## Vedi anche

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
