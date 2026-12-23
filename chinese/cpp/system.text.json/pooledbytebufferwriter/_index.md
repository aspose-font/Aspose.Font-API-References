---
title: "System::Text::Json::PooledByteBufferWriter 类"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::PooledByteBufferWriter 类。"
type: docs
weight: 2300
url: /zh/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Advance](./advance/)(int32_t) override | 通知 IBufferWriter 实现已向输出写入 **count** 个元素。 |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | 不执行任何操作。 |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | 返回一个可写入的 [Memory](../../system/memory/)，并保证至少包含 **sizeHint** 个元素。 |
| [GetSpan](./getspan/)(int32_t) override | 返回一个可写入的 [Span](../../system/span/)，并保证至少包含 **sizeHint** 个元素。 |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## 另请参阅

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
