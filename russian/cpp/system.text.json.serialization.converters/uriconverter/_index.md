---
title: "Класс System::Text::Json::Serialization::Converters::UriConverter"
linktitle: "UriConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::UriConverter в C++."
type: docs
weight: 5600
url: /ru/cpp/system.text.json.serialization.converters/uriconverter/
---
## UriConverter class




```cpp
class UriConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<System::SharedPtr<Uri>>
```

## Методы

| Метод | Описание |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Uri\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Uri\>, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## См. также

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
