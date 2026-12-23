---
title: "System::Text::Json::JsonMemoryMarshal::Cast 方法"
linktitle: "Cast"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Json::JsonMemoryMarshal::Cast 方法。将一种原始类型 TFrom 的只读 span 转换为另一种原始类型 TTo（在 C++ 中）。"
type: docs
weight: 100
url: /zh/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


将只读跨度的原始类型 TFrom 转换为另一种原始类型 TTo。

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| 参数 | 描述 |
| --- | --- |
| TFrom | span 的源类型。 |
| TTo | span 的目标类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | 要转换的 span。 |

### ReturnValue

目标类型的只读 span。

## 另请参阅

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
