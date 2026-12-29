---
title: "System::Text::Json::PooledByteBufferWriter class"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font для C++"
description: "Как использовать System::Text::Json::PooledByteBufferWriter class в C++."
type: docs
weight: 2300
url: /ru/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Методы

| Метод | Описание |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Уведомляет реализацию IBufferWriter о том, что в вывод было записано **count** элементов. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | Ничего не делает. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Возвращает [Memory](../../system/memory/), в который можно записывать, и который гарантированно содержит не менее **sizeHint** элементов. |
| [GetSpan](./getspan/)(int32_t) override | Возвращает [Span](../../system/span/), в который можно записывать, и который гарантированно содержит не менее **sizeHint** элементов. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## См. также

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
