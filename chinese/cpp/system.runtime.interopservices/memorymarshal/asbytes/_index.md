---
title: "System::Runtime::InteropServices::MemoryMarshal::AsBytes method"
linktitle: "AsBytes"
second_title: "Aspose.Font 适用于 C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsBytes 方法。将一个原始类型 T 的 Span 转换为 C++ 中的字节 Span。"
type: docs
weight: 100
url: /zh/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


将一个原始类型 T 的 [Span](../../../system/span/) 转换为字节的 [Span](../../../system/span/)。

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| 参数 | 描述 |
| --- | --- |
| T | span 中元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| span | const Span\<T\>\& | 要转换的 span。 |

### ReturnValue

表示与原始 span 相同内存的字节 span。

## 另请参阅

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
