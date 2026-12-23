---
title: "System::Buffers::ArrayBufferWriter 类"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ArrayBufferWriter 类。表示一种基于堆、基于数组的输出接收器，可在 C++ 中向其写入数据。"
type: docs
weight: 100
url: /zh/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


表示基于堆、以数组为后备的输出接收器，可向其写入数据。

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| 参数 | 描述 |
| --- | --- |
| T | 写入器持有的元素类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [Advance](./advance/)(int32_t) override | 通知写入器已向输出 Span/Memory 写入 **count** 量的数据。 |
| [ArrayBufferWriter](./arraybufferwriter/)() | 创建一个 [ArrayBufferWriter](./) 实例，可向其写入数据，使用默认的初始容量。 |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | 创建一个 [ArrayBufferWriter](./) 实例，可向其写入数据，使用指定的初始容量。 |
| [Clear](./clear/)() | 清除写入到底层缓冲区的数据。 |
| [get_Capacity](./get_capacity/)() const | 返回底层缓冲区的总空间量。 |
| [get_FreeCapacity](./get_freecapacity/)() const | 返回仍可写入而无需强制底层缓冲区增长的可用空间量。 |
| [get_WrittenCount](./get_writtencount/)() const | 返回迄今为止写入到底层缓冲区的数据量。 |
| [get_WrittenMemory](./get_writtenmemory/)() const | 返回迄今为止写入到底层缓冲区的数据，作为 [ReadOnlyMemory](../../system/readonlymemory/)。 |
| [get_WrittenSpan](./get_writtenspan/)() const | 返回迄今为止写入到底层缓冲区的数据，作为 [ReadOnlySpan](../../system/readonlyspan/)。 |
| [GetMemory](./getmemory/)(int32_t) override | 返回一个用于写入的 [Memory](../../system/memory/)，其长度至少为请求的长度（由 **sizeHint** 指定）。如果未提供 **sizeHint**（或其等于 0），则返回某个非空缓冲区。 |
| [GetSpan](./getspan/)(int32_t) override | 返回一个用于写入的 [Span](../../system/span/)，其长度至少为请求的长度（由 **sizeHint** 指定）。如果未提供 **sizeHint**（或其等于 0），则返回某个非空缓冲区。 |
| [ResetWrittenCount](./resetwrittencount/)() | 在不将内容清零的情况下重置写入到底层缓冲区的数据。 |

## 另请参阅

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
