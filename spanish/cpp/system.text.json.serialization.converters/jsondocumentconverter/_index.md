---
title: "Clase System::Text::Json::Serialization::Converters::JsonDocumentConverter"
linktitle: "JsonDocumentConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::JsonDocumentConverter en C++."
type: docs
weight: 2900
url: /es/cpp/system.text.json.serialization.converters/jsondocumentconverter/
---
## JsonDocumentConverter class




```cpp
class JsonDocumentConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<JsonDocument>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonDocument\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
