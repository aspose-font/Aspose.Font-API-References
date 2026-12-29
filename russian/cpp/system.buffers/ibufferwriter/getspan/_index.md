---
title: "Метод System::Buffers::IBufferWriter::GetSpan"
linktitle: "GetSpan"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::IBufferWriter::GetSpan. Возвращает Span, в который можно записывать, и который гарантированно содержит как минимум sizeHint элементов в C++."
type: docs
weight: 300
url: /ru/cpp/system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan method


Возвращает [Span](../../../system/span/), в который можно записывать, и который гарантированно содержит как минимум **sizeHint** элементов.

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| sizeHint | int32_t | Минимальное количество элементов, которое должно быть доступно. |

### ReturnValue

Объект [Span](../../../system/span/), в который можно записывать.

## См. также

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
