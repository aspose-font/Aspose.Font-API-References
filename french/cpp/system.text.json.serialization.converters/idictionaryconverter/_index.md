---
title: "classe System::Text::Json::Serialization::Converters::IDictionaryConverter"
linktitle: "IDictionaryConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::IDictionaryConverter en C++."
type: docs
weight: 1700
url: /fr/cpp/system.text.json.serialization.converters/idictionaryconverter/
---
## IDictionaryConverter class




```cpp
template<typename TDictionary>class IDictionaryConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, String, System::SharedPtr<Object>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override |  |
## Voir aussi

* Class [JsonDictionaryConverter](../../system.text.json.serialization/jsondictionaryconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
