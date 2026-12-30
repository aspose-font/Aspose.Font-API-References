---
title: "System::Buffers::ArrayBufferWriter::GetSpan método"
linktitle: "GetSpan"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan método. Devuelve un Span para escribir que tiene al menos la longitud solicitada (especificada por sizeHint). Si no se proporciona sizeHint (o su valor es 0), se devuelve algún búfer no vacío en C++."
type: docs
weight: 1000
url: /es/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


Devuelve un [Span](../../../system/span/) para escribir que tiene al menos la longitud solicitada (especificada por **sizeHint**). Si no se proporciona **sizeHint** (o su valor es 0), se devuelve algún búfer no vacío.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sizeHint | int32_t | El número mínimo de elementos que deben estar disponibles. |

### ReturnValue

Un [Span](../../../system/span/) al que se puede escribir.
## Observaciones



Esto nunca devolverá un [Span](../../../system/span/) vacío.

No hay garantía de que llamadas sucesivas devuelvan el mismo búfer o un búfer del mismo tamaño.

Debe solicitar un nuevo búfer después de llamar a Advance para continuar escribiendo más datos y no puede escribir en un búfer adquirido previamente.

## Ver también

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
