---
title: "Метод System::Buffers::ReadOnlySequence::Slice"
linktitle: "Срез"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::ReadOnlySequence::Slice. Создаёт срез последовательности, определяемый начальной и конечной позицией в C++."
type: docs
weight: 1400
url: /ru/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


Создаёт срез последовательности, определённый начальной и конечной позицией.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| start | const SequencePosition\& | Позиция первого элемента среза. |
| end | const SequencePosition\& | Позиция сразу после последнего элемента среза. |

### ReturnValue

Объект [ReadOnlySequence](../), представляющий запрошенный поддиапазон.

## См. также

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


Создаёт срез последовательности, начинающийся с заданного смещения.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| start | int64_t | Смещение первого элемента среза. |

### ReturnValue

Объект [ReadOnlySequence](../), представляющий запрошенный поддиапазон.

## См. также

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


Создаёт срез последовательности, определённый началом и длиной.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| start | int64_t | Смещение первого элемента среза. |
| длина | int64_t | Количество элементов в срезе. |

### ReturnValue

Объект [ReadOnlySequence](../), представляющий запрошенный поддиапазон.

## См. также

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
