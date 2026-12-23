---
title: "System::Runtime::InteropServices::MemoryMarshal::GetReference 方法"
linktitle: "GetReference"
second_title: "Aspose.Font 适用于 C++"
description: "System::Runtime::InteropServices::MemoryMarshal::GetReference 方法。获取 C++ 中指定只读 span 的第一个元素的引用。"
type: docs
weight: 400
url: /zh/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


获取指定只读 span 的第一个元素的引用。

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| 参数 | 描述 |
| --- | --- |
| T | 只读 span 中元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | 要访问的只读 span。 |

### ReturnValue

只读 span 第一个元素的引用。

## 另请参阅

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


获取指定 span 的第一个元素的引用。

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| 参数 | 描述 |
| --- | --- |
| T | span 中元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| span | const Span\<T\>\& | 要访问的 span。 |

### ReturnValue

对 span 第一个元素的引用。

## 另请参阅

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
