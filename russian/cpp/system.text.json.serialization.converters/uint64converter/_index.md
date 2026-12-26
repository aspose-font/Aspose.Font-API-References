---
title: "System::Text::Json::Serialization::Converters::UInt64Converter класс."
linktitle: "UInt64Converter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::UInt64Converter в C++."
type: docs
weight: 5400
url: /ru/cpp/system.text.json.serialization.converters/uint64converter/
---
## UInt64Converter class




```cpp
class UInt64Converter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<uint64_t>
```

## Методы

| Метод | Описание |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [UInt64Converter](./uint64converter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, uint64_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, uint64_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, uint64_t, JsonNumberHandling) override |  |
## См. также

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
