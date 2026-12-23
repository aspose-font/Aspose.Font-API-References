---
title: "System::Buffers::IBufferWriter::GetMemory 方法"
linktitle: "GetMemory"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::IBufferWriter::GetMemory 方法。 返回一个可写入的 Memory，并保证至少包含 sizeHint 个元素（C++）。"
type: docs
weight: 200
url: /zh/cpp/system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory method


返回一个可写入的 [Memory](../../../system/memory/) ，并保证至少包含 **sizeHint** 个元素。

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sizeHint | int32_t | 必须可用的最小元素数量。 |

### ReturnValue

一个可写入的 [Memory](../../../system/memory/)。

## 另请参阅

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
