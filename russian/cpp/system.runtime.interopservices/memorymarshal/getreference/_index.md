---
title: "System::Runtime::InteropServices::MemoryMarshal::GetReference метод"
linktitle: "GetReference"
second_title: "Aspose.Font для C++"
description: "System::Runtime::InteropServices::MemoryMarshal::GetReference метод. Получает ссылку на первый элемент указанного только для чтения span в C++."
type: docs
weight: 400
url: /ru/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


Получает ссылку на первый элемент указанного span только для чтения.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в только для чтения span. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | Только для чтения span для доступа. |

### ReturnValue

Ссылка на первый элемент только для чтения span.

## См. также

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


Получает ссылку на первый элемент указанного span.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в span. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| span | const Span\<T\>\& | Span для доступа. |

### ReturnValue

Ссылка на первый элемент span.

## См. также

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
