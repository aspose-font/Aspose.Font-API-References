---
title: "System::Buffers::IBufferWriter::GetSpan metodo"
linktitle: "GetSpan"
second_title: "Aspose.Font per C++"
description: "System::Buffers::IBufferWriter::GetSpan metodo. Restituisce uno Span che può essere scritto e garantisce di avere almeno sizeHint elementi in C++."
type: docs
weight: 300
url: /it/cpp/system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan method


Restituisce un [Span](../../../system/span/) che può essere scritto e garantisce di avere almeno **sizeHint** elementi.

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sizeHint | int32_t | Il numero minimo di elementi che devono essere disponibili. |

### ReturnValue

Un [Span](../../../system/span/) su cui è possibile scrivere.

## Vedi anche

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
