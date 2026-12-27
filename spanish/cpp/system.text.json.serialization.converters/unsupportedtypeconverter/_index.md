---
title: "Clase System::Text::Json::Serialization::Converters::UnsupportedTypeConverter"
linktitle: "UnsupportedTypeConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::UnsupportedTypeConverter en C++."
type: docs
weight: 5500
url: /es/cpp/system.text.json.serialization.converters/unsupportedtypeconverter/
---
## UnsupportedTypeConverter class




```cpp
template<typename T>class UnsupportedTypeConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_ErrorMessage](./get_errormessage/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [UnsupportedTypeConverter](./unsupportedtypeconverter/)(String) |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
