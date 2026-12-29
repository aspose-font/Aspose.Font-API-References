---
title: "System::Buffers::ReadOnlySequence::TryGet метод"
linktitle: "TryGet"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ReadOnlySequence::TryGet метод. Получает блок памяти, содержащий заданную позицию, в C++."
type: docs
weight: 1500
url: /ru/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Получает блок памяти, содержащий заданную позицию.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| позиция | SequencePosition\& | На входе — позиция, идентифицирующая сегмент. На выходе обновляется до позиции первого элемента следующего сегмента (если **advance** истинно), иначе остаётся в конце возвращённой памяти. |
| память | ReadOnlyMemory\<T\>\& | Когда этот метод возвращается, содержит блок памяти, начинающийся с указанной позиции. |
| переместить | bool | True, чтобы переместить позицию к следующему сегменту после чтения. |

### ReturnValue

True, если сегмент найден и **memory** была заполнена; иначе false.

## См. также

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
