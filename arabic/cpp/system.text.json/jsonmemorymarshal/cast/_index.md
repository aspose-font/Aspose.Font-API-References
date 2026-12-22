---
title: "طريقة System::Text::Json::JsonMemoryMarshal::Cast"
linktitle: "Cast"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::Json::JsonMemoryMarshal::Cast. تقوم بتحويل نطاق قراءة فقط من نوع بدائي TFrom إلى نوع بدائي آخر TTo في C++."
type: docs
weight: 100
url: /ar/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


يقوم بتحويل نطاق للقراءة فقط من نوع بدائي واحد TFrom إلى نوع بدائي آخر TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| معامل | الوصف |
| --- | --- |
| TFrom | نوع المصدر للـ span. |
| TTo | نوع الهدف للـ span. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | النطاق للتحويل. |

### ReturnValue

نطاق قراءة فقط من النوع المستهدف.

## انظر أيضًا

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
