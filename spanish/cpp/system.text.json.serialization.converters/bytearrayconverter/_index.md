---
title: "clase System::Text::Json::Serialization::Converters::ByteArrayConverter"
linktitle: "ByteArrayConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::ByteArrayConverter en C++."
type: docs
weight: 300
url: /es/cpp/system.text.json.serialization.converters/bytearrayconverter/
---
## ByteArrayConverter class




```cpp
class ByteArrayConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Array<uint8_t>>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Array\<uint8_t\>\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
