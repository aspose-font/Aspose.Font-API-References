---
title: "Метод System::Buffers::BuffersExtensions::CopyTo"
linktitle: "CopyTo"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::BuffersExtensions::CopyTo. Копирует элементы заданного ReadOnlySequence в целевой span в C++."
type: docs
weight: 100
url: /ru/cpp/system.buffers/buffersextensions/copyto/
---
## BuffersExtensions::CopyTo method


Копирует элементы заданного [ReadOnlySequence](../../readonlysequence/) в целевой span.

```cpp
template<typename T> static void System::Buffers::BuffersExtensions::CopyTo(const ReadOnlySequence<T> &source, Span<T> destination)
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| source | const ReadOnlySequence\<T\>\& | Последовательность, элементы которой копируются. |
| destination | Span\<T\> | Целевой span для заполнения. |

## См. также

* Class [ReadOnlySequence](../../readonlysequence/)
* Class [Span](../../../system/span/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
