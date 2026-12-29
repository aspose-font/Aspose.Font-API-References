---
title: "Класс System::Text::Json::Serialization::Converters::DictionaryDefaultConverter"
linktitle: "DictionaryDefaultConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::DictionaryDefaultConverter в C++."
type: docs
weight: 1100
url: /ru/cpp/system.text.json.serialization.converters/dictionarydefaultconverter/
---
## DictionaryDefaultConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class DictionaryDefaultConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, TKey, TValue>
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
## См. также

* Class [JsonDictionaryConverter< TDictionary, TKey, TValue >](../../system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
