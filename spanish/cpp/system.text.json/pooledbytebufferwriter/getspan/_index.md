---
title: "System::Text::Json::PooledByteBufferWriter::GetSpan método"
linktitle: "GetSpan"
second_title: "Aspose.Font para C++"
description: "System::Text::Json::PooledByteBufferWriter::GetSpan método. Devuelve un Span que puede ser escrito y se garantiza que tiene al menos sizeHint elementos en C++."
type: docs
weight: 1200
url: /es/cpp/system.text.json/pooledbytebufferwriter/getspan/
---
## PooledByteBufferWriter::GetSpan method


Devuelve un [Span](../../../system/span/) que puede ser escrito y se garantiza que tenga al menos **sizeHint** elementos.

```cpp
Span<uint8_t> System::Text::Json::PooledByteBufferWriter::GetSpan(int32_t sizeHint=MinimumBufferSize) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sizeHint | int32_t | El número mínimo de elementos que deben estar disponibles. |

### ReturnValue

Un [Span](../../../system/span/) al que se puede escribir.

## Ver también

* Class [Span](../../../system/span/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
