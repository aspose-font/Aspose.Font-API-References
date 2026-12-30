---
title: "Klasse System::Text::Json::Serialization::Converters::JsonNodeConverter"
linktitle: "JsonNodeConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::Serialization::Converters::JsonNodeConverter in C++ verwendet."
type: docs
weight: 3200
url: /de/cpp/system.text.json.serialization.converters/jsonnodeconverter/
---
## JsonNodeConverter class




```cpp
class JsonNodeConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonNode>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [Create](./create/)(JsonElement, Nullable\<Nodes::JsonNodeOptions\>) |  |
| static [get_Instance](./get_instance/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonNode\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Siehe auch

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
