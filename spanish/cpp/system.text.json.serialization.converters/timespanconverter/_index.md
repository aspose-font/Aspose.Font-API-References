---
title: "System::Text::Json::Serialization::Converters::TimeSpanConverter clase"
linktitle: "TimeSpanConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::TimeSpanConverter en C++."
type: docs
weight: 5100
url: /es/cpp/system.text.json.serialization.converters/timespanconverter/
---
## TimeSpanConverter class




```cpp
class TimeSpanConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<TimeSpan>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, TimeSpan, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, TimeSpan, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Ver también

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
