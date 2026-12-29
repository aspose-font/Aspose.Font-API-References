---
title: "Класс System::Text::Json::Serialization::Converters::JsonValueConverter"
linktitle: "JsonValueConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::JsonValueConverter в C++."
type: docs
weight: 3500
url: /ru/cpp/system.text.json.serialization.converters/jsonvalueconverter/
---
## JsonValueConverter class




```cpp
class JsonValueConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonValueBase>>
```

## Методы

| Метод | Описание |
| --- | --- |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadNonNullPrimitiveValue](./readnonnullprimitivevalue/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonValueBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## См. также

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
