---
title: "Метод System::Buffers::BuffersExtensions::ToArray"
linktitle: "ToArray"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::BuffersExtensions::ToArray. Копирует элементы заданного ReadOnlySequence в вновь выделенный массив в C++."
type: docs
weight: 200
url: /ru/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


Копирует элементы заданного [ReadOnlySequence](../../readonlysequence/) в вновь выделенный массив.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| последовательность | const ReadOnlySequence\<T\>\& | Последовательность, элементы которой копируются. |

### ReturnValue

Новый массив, содержащий копию элементов последовательности.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
