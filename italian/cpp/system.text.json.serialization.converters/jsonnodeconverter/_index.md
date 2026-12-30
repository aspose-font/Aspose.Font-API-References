---
title: "System::Text::Json::Serialization::Converters::JsonNodeConverter classe"
linktitle: "JsonNodeConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::JsonNodeConverter in C++."
type: docs
weight: 3200
url: /it/cpp/system.text.json.serialization.converters/jsonnodeconverter/
---
## JsonNodeConverter class




```cpp
class JsonNodeConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonNode>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [Create](./create/)(JsonElement, Nullable\<Nodes::JsonNodeOptions\>) |  |
| static [get_Instance](./get_instance/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonNode\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
