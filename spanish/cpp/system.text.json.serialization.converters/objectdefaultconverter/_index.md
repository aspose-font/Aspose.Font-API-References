---
title: "clase System::Text::Json::Serialization::Converters::ObjectDefaultConverter"
linktitle: "ObjectDefaultConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::ObjectDefaultConverter en C++."
type: docs
weight: 4100
url: /es/cpp/system.text.json.serialization.converters/objectdefaultconverter/
---
## ObjectDefaultConverter class




```cpp
template<typename T>class ObjectDefaultConverter : public System::Text::Json::Serialization::JsonObjectConverter<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| static [PopulatePropertiesFastPath](./populatepropertiesfastpath/)(System::SharedPtr\<Object\>, System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>, Utf8JsonReader\&, ReadStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
## Ver también

* Class [JsonObjectConverter](../../system.text.json.serialization/jsonobjectconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
