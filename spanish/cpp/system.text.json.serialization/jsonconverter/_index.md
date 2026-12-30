---
title: "Clase System::Text::Json::Serialization::JsonConverter"
linktitle: "JsonConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::JsonConverter en C++."
type: docs
weight: 800
url: /es/cpp/system.text.json.serialization/jsonconverter/
---
## JsonConverter class




```cpp
template<typename T>class JsonConverter : public System::Text::Json::Serialization::JsonConverterBase
```

## Métodos

| Método | Descripción |
| --- | --- |
| [CanConvert](./canconvert/)(const System::TypeInfo\&) override |  |
| virtual [get_HandleNull](./get_handlenull/)() |  |
| [get_Type](./get_type/)() override |  |
| virtual [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [ReadAsPropertyName](./readaspropertyname/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| virtual [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [WriteAsPropertyName](./writeaspropertyname/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
## Ver también

* Class [JsonConverterBase](../jsonconverterbase/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
