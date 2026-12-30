---
title: "System::Buffers::IBufferWriter::GetMemory método"
linktitle: "GetMemory"
second_title: "Aspose.Font para C++"
description: "System::Buffers::IBufferWriter::GetMemory método. Devuelve una Memory que puede ser escrita y se garantiza que tenga al menos sizeHint elementos en C++."
type: docs
weight: 200
url: /es/cpp/system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory method


Devuelve una [Memory](../../../system/memory/) que puede ser escrita y se garantiza que tenga al menos **sizeHint** elementos.

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sizeHint | int32_t | El número mínimo de elementos que deben estar disponibles. |

### ReturnValue

Un [Memory](../../../system/memory/) al que se puede escribir.

## Ver también

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
