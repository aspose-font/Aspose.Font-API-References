---
title: "System::Text::Json::PooledByteBufferWriter class"
linktitle: "PooledByteBufferWriter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::PooledByteBufferWriter en C++."
type: docs
weight: 2300
url: /fr/cpp/system.text.json/pooledbytebufferwriter/
---
## PooledByteBufferWriter class




```cpp
class PooledByteBufferWriter : public System::Buffers::IBufferWriter<uint8_t>,
                               public System::IDisposable
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Notifie l'implémentation IBufferWriter que **count** éléments ont été écrits dans la sortie. |
| [Clear](./clear/)() |  |
| [ClearAndReturnBuffers](./clearandreturnbuffers/)() |  |
| static [CreateEmptyInstanceForCaching](./createemptyinstanceforcaching/)() |  |
| [Dispose](./dispose/)() override | Ne fait rien. |
| [get_CanGetUnflushedBytes](./get_cangetunflushedbytes/)() |  |
| [get_Capacity](./get_capacity/)() |  |
| [get_UnflushedBytes](./get_unflushedbytes/)() |  |
| [get_WrittenMemory](./get_writtenmemory/)() |  |
| [get_WrittenSpan](./get_writtenspan/)() |  |
| [GetMemory](./getmemory/)(int32_t) override | Renvoie un [Memory](../../system/memory/) qui peut être écrit, et qui est garanti d'avoir au moins **sizeHint** éléments. |
| [GetSpan](./getspan/)(int32_t) override | Renvoie un [Span](../../system/span/) qui peut être écrit, et qui est garanti d'avoir au moins **sizeHint** éléments. |
| [InitializeEmptyInstance](./initializeemptyinstance/)(int32_t) |  |
| [PooledByteBufferWriter](./pooledbytebufferwriter/)(int32_t) |  |
| [WriteToStream](./writetostream/)(System::SharedPtr\<IO::Stream\>) |  |
## Voir aussi

* Class [IBufferWriter](../../system.buffers/ibufferwriter/)
* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
