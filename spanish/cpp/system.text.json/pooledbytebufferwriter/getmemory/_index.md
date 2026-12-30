---
title: "System::Text::Json::PooledByteBufferWriter::GetMemory método"
linktitle: "GetMemory"
second_title: "Aspose.Font para C++"
description: "System::Text::Json::PooledByteBufferWriter::GetMemory método. Devuelve una Memory que puede ser escrita y se garantiza que tiene al menos sizeHint elementos en C++."
type: docs
weight: 1100
url: /es/cpp/system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory method


Devuelve una [Memory](../../../system/memory/) que puede ser escrita y se garantiza que tenga al menos **sizeHint** elementos.

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sizeHint | int32_t | El número mínimo de elementos que deben estar disponibles. |

### ReturnValue

Un [Memory](../../../system/memory/) al que se puede escribir.

## Ver también

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
