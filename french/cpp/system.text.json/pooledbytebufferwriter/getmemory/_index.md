---
title: "Méthode System::Text::Json::PooledByteBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Text::Json::PooledByteBufferWriter::GetMemory. Retourne un Memory qui peut être écrit, et qui est garanti d'avoir au moins sizeHint éléments en C++."
type: docs
weight: 1100
url: /fr/cpp/system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory method


Retourne un [Memory](../../../system/memory/) qui peut être écrit, et qui garantit d'avoir au moins **sizeHint** éléments.

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| sizeHint | int32_t | Le nombre minimum d'éléments qui doivent être disponibles. |

### ReturnValue

Un [Memory](../../../system/memory/) qui peut être écrit.

## Voir aussi

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
