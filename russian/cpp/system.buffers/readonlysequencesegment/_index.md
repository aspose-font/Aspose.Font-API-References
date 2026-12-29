---
title: "System::Buffers::ReadOnlySequenceSegment класс"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ReadOnlySequenceSegment класс. Представляет узел связного списка, содержащий один непрерывный сегмент памяти, участвующий в многосегментном ReadOnlySequence<T> в C++."
type: docs
weight: 800
url: /ru/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Представляет узел связного списка, содержащий один непрерывный сегмент памяти, участвующий в многосегментном [ReadOnlySequence<T>](../readonlysequence/).

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов, хранящихся в сегменте. |
## Методы

| Метод | Описание |
| --- | --- |
| [get_Memory](./get_memory/)() const | Получает непрерывную память, хранящуюся в этом сегменте. |
| [get_Next](./get_next/)() const | Получает следующий сегмент в последовательности. |
| [get_RunningIndex](./get_runningindex/)() const | Получает индекс первого элемента этого сегмента в общей последовательности. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Создаёт пустой сегмент. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Создаёт сегмент, оборачивающий заданный блок памяти. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Устанавливает непрерывную память, хранящуюся в этом сегменте. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Устанавливает следующий сегмент в последовательности. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Устанавливает индекс первого элемента этого сегмента в общей последовательности. |

## См. также

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
