---
title: "System::Buffers::ArrayBufferWriter::GetMemory метод"
linktitle: "GetMemory"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory method. Возвращает объект Memory для записи, который имеет как минимум запрошенную длину (указанную параметром sizeHint). Если sizeHint не предоставлен (или он равен 0), возвращается некоторый непустой буфер в C++."
type: docs
weight: 900
url: /ru/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


Возвращает [Memory](../../../system/memory/) для записи, который имеет как минимум запрошенную длину (указанную параметром **sizeHint**). Если **sizeHint** не предоставлен (или он равен 0), возвращается некоторый непустой буфер.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| sizeHint | int32_t | Минимальное количество элементов, которое должно быть доступно. |

### ReturnValue

Объект [Memory](../../../system/memory/), в который можно записывать.
## Примечания



Это никогда не вернёт пустой [Memory](../../../system/memory/).

Нет гарантии, что последовательные вызовы вернут один и тот же буфер или буфер одинакового размера.

После вызова Advance необходимо запросить новый буфер, чтобы продолжить запись дополнительных данных, и нельзя писать в ранее полученный буфер.

## См. также

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
