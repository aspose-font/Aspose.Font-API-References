---
title: "System::Text::Json::PooledByteBufferWriter class"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font C++ için"
description: "C++'da System::Text::Json::PooledByteBufferWriter sınıfını nasıl kullanılır?"
type: docs
weight: 2300
url: /tr/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Advance](./advance/)(int32_t) override | IBufferWriter uygulamasına **count** öğenin çıktıya yazıldığını bildirir. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | Hiçbir şey yapmaz. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Yazılabilir bir [Memory](../../system/memory/) döndürür ve en az **sizeHint** öğeye sahip olduğu garanti edilir. |
| [GetSpan](./getspan/)(int32_t) override | Yazılabilir bir [Span](../../system/span/) döndürür ve en az **sizeHint** öğeye sahip olduğu garanti edilir. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## Ayrıca Bakınız

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
