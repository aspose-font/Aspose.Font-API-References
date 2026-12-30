---
title: "Метод System::Buffers::IBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::IBufferWriter::GetMemory. Возвращает Memory, в который можно записывать, и который гарантированно содержит как минимум sizeHint элементов в C++."
type: docs
weight: 200
url: /ru/cpp/system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory method


Возвращает [Memory](../../../system/memory/), в который можно записывать, и который гарантированно содержит как минимум **sizeHint** элементов.

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| sizeHint | int32_t | Минимальное количество элементов, которое должно быть доступно. |

### ReturnValue

Объект [Memory](../../../system/memory/), в который можно записывать.

## См. также

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
