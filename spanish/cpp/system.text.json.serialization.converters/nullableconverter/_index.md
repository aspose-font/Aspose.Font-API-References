---
title: "System::Text::Json::Serialization::Converters::NullableConverter clase"
linktitle: "NullableConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::NullableConverter en C++."
type: docs
weight: 3900
url: /es/cpp/system.text.json.serialization.converters/nullableconverter/
---
## NullableConverter class




```cpp
template<typename T>class NullableConverter : public System::Text::Json::Serialization::JsonConverter<Nullable<T>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [get_ConstructorIsParameterized](./get_constructorisparameterized/)() override |  |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_HandleNull](./get_handlenull/)() override |  |
| [get_NullableElementConverter](./get_nullableelementconverter/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [NullableConverter](./nullableconverter/)(System::SharedPtr\<JsonConverter\<T\>\>) |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, Nullable\<T\>\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, Nullable\<T\>, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Nullable\<T\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, Nullable\<T\>, JsonNumberHandling) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
