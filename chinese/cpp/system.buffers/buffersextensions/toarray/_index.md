---
title: "System::Buffers::BuffersExtensions::ToArray 方法"
linktitle: "ToArray"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::BuffersExtensions::ToArray 方法。 将给定的 ReadOnlySequence 的元素复制到新分配的数组中（C++）。"
type: docs
weight: 200
url: /zh/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


将给定的 [ReadOnlySequence](../../readonlysequence/) 的元素复制到新分配的数组中。

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| 参数 | 描述 |
| --- | --- |
| T | 元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 序列 | const ReadOnlySequence\<T\>\& | 被复制元素的序列。 |

### ReturnValue

一个包含序列中元素副本的新数组。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
