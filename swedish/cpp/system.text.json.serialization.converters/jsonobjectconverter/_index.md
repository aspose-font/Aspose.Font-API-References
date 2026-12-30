---
title: "System::Text::Json::Serialization::Converters::JsonObjectConverter-klass"
linktitle: "JsonObjectConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::JsonObjectConverter-klass i C++."
type: docs
weight: 3300
url: /sv/cpp/system.text.json.serialization.converters/jsonobjectconverter/
---
## JsonObjectConverter class




```cpp
class JsonObjectConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonObject>>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [ReadElementAndSetProperty](./readelementandsetproperty/)(System::SharedPtr\<Object\>, String, Utf8JsonReader\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonObject\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteExtensionDataValue](./writeextensiondatavalue/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonObject\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Se även

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
