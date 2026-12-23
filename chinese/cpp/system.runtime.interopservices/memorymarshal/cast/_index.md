---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast method"
linktitle: "Cast"
second_title: "Aspose.Font 适用于 C++"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast 方法。将一个原始类型 TFrom 的 Span 转换为 C++ 中的另一个原始类型 TTo 的 Span。"
type: docs
weight: 300
url: /zh/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


将一个原始类型 TFrom 的 [Span](../../../system/span/) 转换为另一个原始类型 TTo 的 [Span](../../../system/span/)。

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| 参数 | 描述 |
| --- | --- |
| TFrom | span 的源类型。 |
| TTo | span 的目标类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | 要转换的 span。 |

### ReturnValue

目标类型的 span。

## 另请参阅

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
