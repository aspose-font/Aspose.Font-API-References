---
title: "Класс System::Text::Json::Serialization::JsonConverter"
linktitle: "JsonConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::JsonConverter в C++."
type: docs
weight: 800
url: /ru/cpp/system.text.json.serialization/jsonconverter/
---
## JsonConverter class




```cpp
template<typename T>class JsonConverter : public System::Text::Json::Serialization::JsonConverterBase
```

## Методы

| Метод | Описание |
| --- | --- |
| [CanConvert](./canconvert/)(const System::TypeInfo\&) override |  |
| virtual [get_HandleNull](./get_handlenull/)() |  |
| [get_Type](./get_type/)() override |  |
| virtual [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [ReadAsPropertyName](./readaspropertyname/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| virtual [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [WriteAsPropertyName](./writeaspropertyname/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
## См. также

* Class [JsonConverterBase](../jsonconverterbase/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
