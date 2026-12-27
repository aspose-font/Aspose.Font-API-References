---
title: "Clase System::Text::Json::Serialization::Converters::JsonValueConverter"
linktitle: "JsonValueConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::JsonValueConverter en C++."
type: docs
weight: 3500
url: /es/cpp/system.text.json.serialization.converters/jsonvalueconverter/
---
## JsonValueConverter class




```cpp
class JsonValueConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonValueBase>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadNonNullPrimitiveValue](./readnonnullprimitivevalue/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonValueBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
