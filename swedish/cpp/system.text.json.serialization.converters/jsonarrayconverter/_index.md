---
title: "System::Text::Json::Serialization::Converters::JsonArrayConverter klass"
linktitle: "JsonArrayConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::JsonArrayConverter klass i C++."
type: docs
weight: 2800
url: /sv/cpp/system.text.json.serialization.converters/jsonarrayconverter/
---
## JsonArrayConverter class




```cpp
class JsonArrayConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonArray>>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonArray\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Se även

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
