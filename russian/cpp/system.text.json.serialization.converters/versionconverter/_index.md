---
title: "Класс System::Text::Json::Serialization::Converters::VersionConverter"
linktitle: "VersionConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::VersionConverter в C++."
type: docs
weight: 5700
url: /ru/cpp/system.text.json.serialization.converters/versionconverter/
---
## VersionConverter class




```cpp
class VersionConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Version>
```

## Методы

| Метод | Описание |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Version, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Version, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## См. также

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
