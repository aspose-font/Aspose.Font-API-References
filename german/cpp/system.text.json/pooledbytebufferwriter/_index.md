---
title: "System::Text::Json::PooledByteBufferWriter Klasse"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::PooledByteBufferWriter in C++ verwendet."
type: docs
weight: 2300
url: /de/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Benachrichtigt die IBufferWriter-Implementierung, dass **count** Elemente in die Ausgabe geschrieben wurden. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | Tut nichts. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Gibt ein [Memory](../../system/memory/) zurück, das beschrieben werden kann und garantiert mindestens **sizeHint** Elemente enthält. |
| [GetSpan](./getspan/)(int32_t) override | Gibt ein [Span](../../system/span/) zurück, das beschrieben werden kann und garantiert mindestens **sizeHint** Elemente enthält. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## Siehe auch

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
