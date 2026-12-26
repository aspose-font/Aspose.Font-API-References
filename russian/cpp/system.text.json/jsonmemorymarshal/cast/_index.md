---
title: "Метод System::Text::Json::JsonMemoryMarshal::Cast"
linktitle: "Cast"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Json::JsonMemoryMarshal::Cast. Преобразует только‑читаемый спан одного примитивного типа TFrom в другой примитивный тип TTo в C++."
type: docs
weight: 100
url: /ru/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Преобразует только‑для‑чтения спан одного примитивного типа TFrom в другой примитивный тип TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Параметр | Описание |
| --- | --- |
| TFrom | Исходный тип Span. |
| TTo | Целевой тип Span. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | Span для преобразования. |

### ReturnValue

Только‑читаемый спан целевого типа.

## См. также

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
