---
title: "System::Buffers::IBufferWriter::GetSpan 方法"
linktitle: "GetSpan"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::IBufferWriter::GetSpan 方法。 返回一个可写入的 Span，并保证至少包含 sizeHint 个元素（C++）。"
type: docs
weight: 300
url: /zh/cpp/system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan method


返回一个可写入的 [Span](../../../system/span/) ，并保证至少包含 **sizeHint** 个元素。

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sizeHint | int32_t | 必须可用的最小元素数量。 |

### ReturnValue

一个可写入的 [Span](../../../system/span/)。

## 另请参阅

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
