---
title: "System::Text::Json::PooledByteBufferWriter فئة"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام فئة System::Text::Json::PooledByteBufferWriter في C++."
type: docs
weight: 2300
url: /ar/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Advance](./advance/)(int32_t) override | يُخطر تنفيذ IBufferWriter أن **count** عنصرًا تم كتابته إلى الإخراج. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | لا يفعل شيئًا. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | يرجع كائن [Memory](../../system/memory/) يمكن الكتابة إليه، ويضمن أن يحتوي على الأقل على **sizeHint** عنصر. |
| [GetSpan](./getspan/)(int32_t) override | يرجع كائن [Span](../../system/span/) يمكن الكتابة إليه، ويضمن أن يحتوي على الأقل على **sizeHint** عنصر. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## انظر أيضًا

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
