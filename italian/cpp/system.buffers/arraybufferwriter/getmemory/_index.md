---
title: "Metodo System::Buffers::ArrayBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font per C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory metodo. Restituisce un Memory da scrivere che è almeno della lunghezza richiesta (specificata da sizeHint). Se non viene fornito alcun sizeHint (o è uguale a 0), viene restituito un buffer non vuoto in C++."
type: docs
weight: 900
url: /it/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


Restituisce un [Memory](../../../system/memory/) da scrivere che è almeno della lunghezza richiesta (specificata da **sizeHint**). Se non viene fornito alcun **sizeHint** (o è uguale a 0), viene restituito un buffer non vuoto.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sizeHint | int32_t | Il numero minimo di elementi che devono essere disponibili. |

### ReturnValue

Un [Memory](../../../system/memory/) su cui è possibile scrivere.
## Osservazioni



Questo non restituirà mai un [Memory](../../../system/memory/) vuoto.

Non vi è alcuna garanzia che chiamate successive restituiscano lo stesso buffer o un buffer della stessa dimensione.

È necessario richiedere un nuovo buffer dopo aver chiamato Advance per continuare a scrivere altri dati e non è possibile scrivere su un buffer precedentemente acquisito.

## Vedi anche

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
