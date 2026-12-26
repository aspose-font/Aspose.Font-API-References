---
title: "System::Buffers::ReadOnlySequence::ReadOnlySequence конструктор"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ReadOnlySequence::ReadOnlySequence конструктор. Создаёт пустой ReadOnlySequence в C++."
type: docs
weight: 100
url: /ru/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Создаёт пустой [ReadOnlySequence](../).

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## См. также

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Создаёт одно‑сегментную последовательность, оборачивающую указанную непрерывную память.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| память | const ReadOnlyMemory\<T\>\& | Блок памяти, который нужно обернуть как последовательность из одного сегмента. |

## См. также

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Создаёт многосегментную последовательность из диапазона, определённого начальной и конечной позицией.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| start | const SequencePosition\& | Позиция первого элемента. |
| end | const SequencePosition\& | Позиция, следующая за последним элементом. |

## См. также

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Создаёт многосегментную последовательность из связного списка сегментов.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Первый сегмент последовательности. |
| startIndex | int32_t | Смещение первого элемента внутри **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Последний сегмент последовательности. |
| endIndex | int32_t | Смещение, следующее за последним элементом, внутри **endSegment**. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
