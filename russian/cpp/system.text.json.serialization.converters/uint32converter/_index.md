---
title: "System::Text::Json::Serialization::Converters::UInt32Converter класс"
linktitle: "UInt32Converter"
second_title: "Aspose.Font для C++"
description: "Как использовать System::Text::Json::Serialization::Converters::UInt32Converter класс в C++."
type: docs
weight: 5300
url: /ru/cpp/system.text.json.serialization.converters/uint32converter/
---
## UInt32Converter class




```cpp
class UInt32Converter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<uint32_t>
```

## Методы

| Метод | Описание |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [UInt32Converter](./uint32converter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, uint32_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, uint32_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, uint32_t, JsonNumberHandling) override |  |
## См. также

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
