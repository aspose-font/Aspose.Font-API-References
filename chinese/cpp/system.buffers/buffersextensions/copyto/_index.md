---
title: "System::Buffers::BuffersExtensions::CopyTo 方法"
linktitle: "CopyTo"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::BuffersExtensions::CopyTo 方法。 将给定的 ReadOnlySequence 的元素复制到目标 span 中（C++）。"
type: docs
weight: 100
url: /zh/cpp/system.buffers/buffersextensions/copyto/
---
## BuffersExtensions::CopyTo method


将给定的 [ReadOnlySequence](../../readonlysequence/) 的元素复制到目标 span。

```cpp
template<typename T> static void System::Buffers::BuffersExtensions::CopyTo(const ReadOnlySequence<T> &source, Span<T> destination)
```


| 参数 | 描述 |
| --- | --- |
| T | 元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | const ReadOnlySequence\<T\>\& | 被复制元素的序列。 |
| destination | Span\<T\> | 要填充的目标 span。 |

## 另请参阅

* Class [ReadOnlySequence](../../readonlysequence/)
* Class [Span](../../../system/span/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
