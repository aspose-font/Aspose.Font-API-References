---
title: "Metodo System::Text::Json::PooledByteBufferWriter::GetSpan"
linktitle: "GetSpan"
second_title: "Aspose.Font per C++"
description: "Metodo System::Text::Json::PooledByteBufferWriter::GetSpan. Restituisce uno Span su cui è possibile scrivere ed è garantito che contenga almeno sizeHint elementi in C++."
type: docs
weight: 1200
url: /it/cpp/system.text.json/pooledbytebufferwriter/getspan/
---
## PooledByteBufferWriter::GetSpan method


Restituisce un [Span](../../../system/span/) che può essere scritto e garantisce di avere almeno **sizeHint** elementi.

```cpp
Span<uint8_t> System::Text::Json::PooledByteBufferWriter::GetSpan(int32_t sizeHint=MinimumBufferSize) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sizeHint | int32_t | Il numero minimo di elementi che devono essere disponibili. |

### ReturnValue

Un [Span](../../../system/span/) su cui è possibile scrivere.

## Vedi anche

* Class [Span](../../../system/span/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
