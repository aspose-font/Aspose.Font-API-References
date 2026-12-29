---
title: "classe System::Text::Json::PooledByteBufferWriter"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::PooledByteBufferWriter in C++."
type: docs
weight: 2300
url: /it/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Notifica l'implementazione di IBufferWriter che **count** elementi sono stati scritti sull'output. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | Non fa nulla. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Restituisce un oggetto [Memory](../../system/memory/) su cui è possibile scrivere, garantito contenere almeno **sizeHint** elementi. |
| [GetSpan](./getspan/)(int32_t) override | Restituisce uno [Span](../../system/span/) su cui è possibile scrivere, garantito contenere almeno **sizeHint** elementi. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## Vedi anche

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
