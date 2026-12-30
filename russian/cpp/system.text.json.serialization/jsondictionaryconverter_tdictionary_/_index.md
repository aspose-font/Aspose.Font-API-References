---
title: "Класс System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary >"
linktitle: "JsonDictionaryConverter< TDictionary >"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary > в C++."
type: docs
weight: 1200
url: /ru/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary_/
---
## JsonDictionaryConverter< TDictionary > class




```cpp
template<typename TDictionary>class JsonDictionaryConverter< TDictionary > : public System::Text::Json::Serialization::JsonResumableConverter<TDictionary>
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| virtual [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
## См. также

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
