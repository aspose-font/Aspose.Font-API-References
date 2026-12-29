---
title: "Clase System::Text::Json::Serialization::Converters::ByteConverter"
linktitle: "ByteConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::ByteConverter en C++."
type: docs
weight: 400
url: /es/cpp/system.text.json.serialization.converters/byteconverter/
---
## ByteConverter class




```cpp
class ByteConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<uint8_t>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [ByteConverter](./byteconverter/)() |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, uint8_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, uint8_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, uint8_t, JsonNumberHandling) override |  |
## Ver también

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
