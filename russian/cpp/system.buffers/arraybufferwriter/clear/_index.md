---
title: "System::Buffers::ArrayBufferWriter::Clear метод"
linktitle: "Очистить"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ArrayBufferWriter::Clear метод. Очищает данные, записанные в базовый буфер, в C++."
type: docs
weight: 300
url: /ru/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


Очищает данные, записанные в базовый буфер.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## Примечания



Перед повторным использованием необходимо сбросить или очистить [ArrayBufferWriter](../).

Метод ResetWrittenCount работает быстрее, поскольку он только обнуляет индекс писателя, тогда как метод Clear дополнительно зануляет содержимое базового буфера.

## См. также

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
