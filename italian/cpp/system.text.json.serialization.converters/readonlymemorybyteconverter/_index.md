---
title: "classe System::Text::Json::Serialization::Converters::ReadOnlyMemoryByteConverter"
linktitle: "ReadOnlyMemoryByteConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::ReadOnlyMemoryByteConverter in C++."
type: docs
weight: 4400
url: /it/cpp/system.text.json.serialization.converters/readonlymemorybyteconverter/
---
## ReadOnlyMemoryByteConverter class




```cpp
class ReadOnlyMemoryByteConverter : public System::Text::Json::Serialization::JsonConverter<ReadOnlyMemory<uint8_t>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, ReadOnlyMemory\<uint8_t\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
