---
title: "System::Buffers::ArrayBufferWriter::GetSpan method"
linktitle: "GetSpan"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan method. Возвращает объект Span для записи, который имеет как минимум запрошенную длину (указанную параметром sizeHint). Если sizeHint не предоставлен (или он равен 0), возвращается некоторый непустой буфер в C++."
type: docs
weight: 1000
url: /ru/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


Возвращает [Span](../../../system/span/) для записи, который имеет как минимум запрошенную длину (указанную параметром **sizeHint**). Если **sizeHint** не предоставлен (или он равен 0), возвращается некоторый непустой буфер.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| sizeHint | int32_t | Минимальное количество элементов, которое должно быть доступно. |

### ReturnValue

Объект [Span](../../../system/span/), в который можно записывать.
## Примечания



Это никогда не вернёт пустой [Span](../../../system/span/).

Нет гарантии, что последовательные вызовы вернут один и тот же буфер или буфер одинакового размера.

После вызова Advance необходимо запросить новый буфер, чтобы продолжить запись дополнительных данных, и нельзя писать в ранее полученный буфер.

## См. также

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
