---
title: "System::Buffers::ArrayBufferWriter::Advance метод"
linktitle: "Advance"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ArrayBufferWriter::Advance метод. Уведомляет писатель о том, что указанное количество данных было записано в выходной Span/Memory в C++."
type: docs
weight: 200
url: /ru/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Уведомляет writer, что **count** объём данных был записан в выходной Span/Memory.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| count | int32_t | Количество элементов, которые были записаны. |
## Примечания



После вызова Advance необходимо запросить новый буфер, чтобы продолжить запись дополнительных данных, и нельзя писать в ранее полученный буфер.

## См. также

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
