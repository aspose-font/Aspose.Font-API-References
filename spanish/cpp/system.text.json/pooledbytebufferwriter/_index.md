---
title: "System::Text::Json::PooledByteBufferWriter class"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font para C++"
description: "Cómo usar System::Text::Json::PooledByteBufferWriter class en C++."
type: docs
weight: 2300
url: /es/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Notifica a la implementación de IBufferWriter que se escribieron **count** elementos en la salida. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | No hace nada. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Devuelve un [Memory](../../system/memory/) que puede ser escrito y se garantiza que contiene al menos **sizeHint** elementos. |
| [GetSpan](./getspan/)(int32_t) override | Devuelve un [Span](../../system/span/) que puede ser escrito y se garantiza que contiene al menos **sizeHint** elementos. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## Ver también

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
