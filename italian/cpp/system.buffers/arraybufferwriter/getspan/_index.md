---
title: "System::Buffers::ArrayBufferWriter::GetSpan metodo"
linktitle: "GetSpan"
second_title: "Aspose.Font per C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan metodo. Restituisce uno Span da scrivere che è almeno della lunghezza richiesta (specificata da sizeHint). Se non viene fornito alcun sizeHint (o è uguale a 0), viene restituito un buffer non vuoto in C++."
type: docs
weight: 1000
url: /it/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


Restituisce un [Span](../../../system/span/) da scrivere che è almeno della lunghezza richiesta (specificata da **sizeHint**). Se non viene fornito alcun **sizeHint** (o è uguale a 0), viene restituito un buffer non vuoto.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sizeHint | int32_t | Il numero minimo di elementi che devono essere disponibili. |

### ReturnValue

Un [Span](../../../system/span/) su cui è possibile scrivere.
## Osservazioni



Questo non restituirà mai un [Span](../../../system/span/) vuoto.

Non vi è alcuna garanzia che chiamate successive restituiscano lo stesso buffer o un buffer della stessa dimensione.

È necessario richiedere un nuovo buffer dopo aver chiamato Advance per continuare a scrivere altri dati e non è possibile scrivere su un buffer precedentemente acquisito.

## Vedi anche

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
