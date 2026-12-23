---
title: "System::Text::Json::PooledByteBufferWriter::GetSpan 方法"
linktitle: "GetSpan"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Json::PooledByteBufferWriter::GetSpan 方法。返回一个可写入的 Span，并且在 C++ 中保证至少有 sizeHint 个元素。"
type: docs
weight: 1200
url: /zh/cpp/system.text.json/pooledbytebufferwriter/getspan/
---
## PooledByteBufferWriter::GetSpan method


返回一个可写入的 [Span](../../../system/span/) ，并保证至少包含 **sizeHint** 个元素。

```cpp
Span<uint8_t> System::Text::Json::PooledByteBufferWriter::GetSpan(int32_t sizeHint=MinimumBufferSize) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sizeHint | int32_t | 必须可用的最小元素数量。 |

### ReturnValue

一个可写入的 [Span](../../../system/span/)。

## 另请参阅

* Class [Span](../../../system/span/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
