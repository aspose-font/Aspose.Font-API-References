---
title: "System::Buffers::ArrayBufferWriter::GetMemory método"
linktitle: "GetMemory"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory método. Devuelve un Memory para escribir que tiene al menos la longitud solicitada (especificada por sizeHint). Si no se proporciona sizeHint (o su valor es 0), se devuelve algún búfer no vacío en C++."
type: docs
weight: 900
url: /es/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


Devuelve un [Memory](../../../system/memory/) para escribir que tiene al menos la longitud solicitada (especificada por **sizeHint**). Si no se proporciona **sizeHint** (o su valor es 0), se devuelve algún búfer no vacío.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sizeHint | int32_t | El número mínimo de elementos que deben estar disponibles. |

### ReturnValue

Un [Memory](../../../system/memory/) al que se puede escribir.
## Observaciones



Esto nunca devolverá un [Memory](../../../system/memory/) vacío.

No hay garantía de que llamadas sucesivas devuelvan el mismo búfer o un búfer del mismo tamaño.

Debe solicitar un nuevo búfer después de llamar a Advance para continuar escribiendo más datos y no puede escribir en un búfer adquirido previamente.

## Ver también

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
