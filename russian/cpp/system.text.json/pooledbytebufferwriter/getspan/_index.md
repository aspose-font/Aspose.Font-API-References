---
title: "Метод System::Text::Json::PooledByteBufferWriter::GetSpan"
linktitle: "GetSpan"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Json::PooledByteBufferWriter::GetSpan. Возвращает объект Span, в который можно записывать, и который гарантированно содержит как минимум sizeHint элементов в C++."
type: docs
weight: 1200
url: /ru/cpp/system.text.json/pooledbytebufferwriter/getspan/
---
## PooledByteBufferWriter::GetSpan method


Возвращает [Span](../../../system/span/), в который можно записывать, и который гарантированно содержит как минимум **sizeHint** элементов.

```cpp
Span<uint8_t> System::Text::Json::PooledByteBufferWriter::GetSpan(int32_t sizeHint=MinimumBufferSize) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| sizeHint | int32_t | Минимальное количество элементов, которое должно быть доступно. |

### ReturnValue

Объект [Span](../../../system/span/), в который можно записывать.

## См. также

* Class [Span](../../../system/span/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
