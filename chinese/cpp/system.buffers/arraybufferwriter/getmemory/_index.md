---
title: "System::Buffers::ArrayBufferWriter::GetMemory 方法"
linktitle: "GetMemory"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory 方法。返回一个可写入的 Memory，其长度至少为请求的长度（由 sizeHint 指定）。如果未提供 sizeHint（或其等于 0），则返回一些非空缓冲区（在 C++ 中）。"
type: docs
weight: 900
url: /zh/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


返回一个可写入的 [Memory](../../../system/memory/)，其长度至少为请求的长度（由 **sizeHint** 指定）。如果未提供 **sizeHint**（或其等于 0），则返回一些非空缓冲区。

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sizeHint | int32_t | 必须可用的最小元素数量。 |

### ReturnValue

一个可写入的 [Memory](../../../system/memory/)。
## 备注



这永远不会返回空的 [Memory](../../../system/memory/)。

不能保证连续调用会返回相同的缓冲区或相同大小的缓冲区。

在调用 Advance 后必须请求新的缓冲区以继续写入更多数据，且不能写入先前获取的缓冲区。

## 另请参阅

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
