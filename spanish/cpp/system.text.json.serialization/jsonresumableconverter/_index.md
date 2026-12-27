---
title: "Clase System::Text::Json::Serialization::JsonResumableConverter"
linktitle: "JsonResumableConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::JsonResumableConverter en C++."
type: docs
weight: 1600
url: /es/cpp/system.text.json.serialization/jsonresumableconverter/
---
## JsonResumableConverter class




```cpp
template<typename T>class JsonResumableConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../jsonconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
