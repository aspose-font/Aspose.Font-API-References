---
title: "System::Buffers::ReadOnlySequence::GetPosition метод"
linktitle: "GetPosition"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ReadOnlySequence::GetPosition метод. Получает позицию по указанному нулевому смещению от начала последовательности в C++."
type: docs
weight: 1100
url: /ru/cpp/system.buffers/readonlysequence/getposition/
---
## ReadOnlySequence::GetPosition(int64_t) const method


Получает позицию по заданному нулевому смещению от начала последовательности.

```cpp
SequencePosition System::Buffers::ReadOnlySequence<T>::GetPosition(int64_t offset) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| смещение | int64_t | Количество элементов для продвижения. |

### ReturnValue

Полученный [SequencePosition](../../../system/sequenceposition/).

## См. также

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::GetPosition(int64_t, const SequencePosition\&) const method


Получает позицию по заданному нулевому смещению от указанной исходной позиции.

```cpp
SequencePosition System::Buffers::ReadOnlySequence<T>::GetPosition(int64_t offset, const SequencePosition &origin) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| смещение | int64_t | Количество элементов для продвижения. |
| origin | const SequencePosition\& | Позиция, от которой измеряется смещение. |

### ReturnValue

Полученный [SequencePosition](../../../system/sequenceposition/).

## См. также

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
