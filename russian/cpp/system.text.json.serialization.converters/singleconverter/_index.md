---
title: "System::Text::Json::Serialization::Converters::SingleConverter класс"
linktitle: "SingleConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::SingleConverter в C++."
type: docs
weight: 4600
url: /ru/cpp/system.text.json.serialization.converters/singleconverter/
---
## SingleConverter class




```cpp
class SingleConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<float>
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_IsIeeeFloatingPointConverter](./get_isieeefloatingpointconverter/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [SingleConverter](./singleconverter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, float, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, float, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, float, JsonNumberHandling) override |  |
## См. также

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
