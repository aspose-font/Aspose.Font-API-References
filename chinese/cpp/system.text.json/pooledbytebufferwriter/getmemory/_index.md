---
title: "System::Text::Json::PooledByteBufferWriter::GetMemory 方法"
linktitle: "GetMemory"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Json::PooledByteBufferWriter::GetMemory 方法。返回一个可写入的 Memory，并且在 C++ 中保证至少有 sizeHint 个元素。"
type: docs
weight: 1100
url: /zh/cpp/system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory method


返回一个可写入的 [Memory](../../../system/memory/) ，并保证至少包含 **sizeHint** 个元素。

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sizeHint | int32_t | 必须可用的最小元素数量。 |

### ReturnValue

一个可写入的 [Memory](../../../system/memory/)。

## 另请参阅

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
