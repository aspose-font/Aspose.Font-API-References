---
title: "Clase System::Text::Json::Serialization::Converters::JsonObjectConverter"
linktitle: "JsonObjectConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::JsonObjectConverter en C++."
type: docs
weight: 3300
url: /es/cpp/system.text.json.serialization.converters/jsonobjectconverter/
---
## JsonObjectConverter class




```cpp
class JsonObjectConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonObject>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [ReadElementAndSetProperty](./readelementandsetproperty/)(System::SharedPtr\<Object\>, String, Utf8JsonReader\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonObject\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteExtensionDataValue](./writeextensiondatavalue/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonObject\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
