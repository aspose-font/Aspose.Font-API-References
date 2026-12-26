---
title: "Метод System::Text::Json::PooledByteBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Json::PooledByteBufferWriter::GetMemory. Возвращает объект Memory, в который можно записывать, и который гарантированно содержит как минимум sizeHint элементов в C++."
type: docs
weight: 1100
url: /ru/cpp/system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory method


Возвращает [Memory](../../../system/memory/), в который можно записывать, и который гарантированно содержит как минимум **sizeHint** элементов.

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| sizeHint | int32_t | Минимальное количество элементов, которое должно быть доступно. |

### ReturnValue

Объект [Memory](../../../system/memory/), в который можно записывать.

## См. также

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
