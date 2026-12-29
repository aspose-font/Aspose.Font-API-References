---
title: "System::Text::Json::PooledByteBufferWriter klass"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::PooledByteBufferWriter-klassen i C++."
type: docs
weight: 2300
url: /sv/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Meddelar IBufferWriter-implementationen att **count** element har skrivits till utdata. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | Gör ingenting. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Returnerar ett [Memory](../../system/memory/) som kan skrivas till, och som garanterat har minst **sizeHint** element. |
| [GetSpan](./getspan/)(int32_t) override | Returnerar ett [Span](../../system/span/) som kan skrivas till, och som garanterat har minst **sizeHint** element. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## Se även

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
