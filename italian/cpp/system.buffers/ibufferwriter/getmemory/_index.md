---
title: "System::Buffers::IBufferWriter::GetMemory metodo"
linktitle: "GetMemory"
second_title: "Aspose.Font per C++"
description: "System::Buffers::IBufferWriter::GetMemory metodo. Restituisce una Memory che può essere scritta e garantisce di avere almeno sizeHint elementi in C++."
type: docs
weight: 200
url: /it/cpp/system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory method


Restituisce una [Memory](../../../system/memory/) che può essere scritta e garantisce di avere almeno **sizeHint** elementi.

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sizeHint | int32_t | Il numero minimo di elementi che devono essere disponibili. |

### ReturnValue

Un [Memory](../../../system/memory/) su cui è possibile scrivere.

## Vedi anche

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
