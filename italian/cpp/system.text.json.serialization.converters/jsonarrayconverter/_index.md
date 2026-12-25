---
title: "System::Text::Json::Serialization::Converters::JsonArrayConverter classe"
linktitle: "JsonArrayConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare System::Text::Json::Serialization::Converters::JsonArrayConverter classe in C++."
type: docs
weight: 2800
url: /it/cpp/system.text.json.serialization.converters/jsonarrayconverter/
---
## JsonArrayConverter class




```cpp
class JsonArrayConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonArray>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonArray\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
