---
title: "Metodo System::Text::Json::PooledByteBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font per C++"
description: "Metodo System::Text::Json::PooledByteBufferWriter::GetMemory. Restituisce una Memory su cui è possibile scrivere ed è garantito che contenga almeno sizeHint elementi in C++."
type: docs
weight: 1100
url: /it/cpp/system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory method


Restituisce una [Memory](../../../system/memory/) che può essere scritta e garantisce di avere almeno **sizeHint** elementi.

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sizeHint | int32_t | Il numero minimo di elementi che devono essere disponibili. |

### ReturnValue

Un [Memory](../../../system/memory/) su cui è possibile scrivere.

## Vedi anche

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
