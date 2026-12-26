---
title: "System::Text::Json::Serialization::JsonResumableConverter класс"
linktitle: "JsonResumableConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::JsonResumableConverter в C++."
type: docs
weight: 1600
url: /ru/cpp/system.text.json.serialization/jsonresumableconverter/
---
## JsonResumableConverter class




```cpp
template<typename T>class JsonResumableConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## См. также

* Class [JsonConverter](../jsonconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
