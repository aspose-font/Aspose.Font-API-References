---
title: "System::Buffers::IBufferWriter::GetSpan método"
linktitle: "GetSpan"
second_title: "Aspose.Font para C++"
description: "System::Buffers::IBufferWriter::GetSpan método. Devuelve un Span que puede ser escrito y se garantiza que tenga al menos sizeHint elementos en C++."
type: docs
weight: 300
url: /es/cpp/system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan method


Devuelve un [Span](../../../system/span/) que puede ser escrito y se garantiza que tenga al menos **sizeHint** elementos.

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sizeHint | int32_t | El número mínimo de elementos que deben estar disponibles. |

### ReturnValue

Un [Span](../../../system/span/) al que se puede escribir.

## Ver también

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
