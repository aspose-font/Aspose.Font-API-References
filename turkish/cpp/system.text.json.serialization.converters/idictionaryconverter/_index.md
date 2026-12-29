---
title: "System::Text::Json::Serialization::Converters::IDictionaryConverter sınıfı"
linktitle: "IDictionaryConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::IDictionaryConverter sınıfını nasıl kullanılır."
type: docs
weight: 1700
url: /tr/cpp/system.text.json.serialization.converters/idictionaryconverter/
---
## IDictionaryConverter class




```cpp
template<typename TDictionary>class IDictionaryConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, String, System::SharedPtr<Object>>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override |  |
## Ayrıca Bakınız

* Class [JsonDictionaryConverter](../../system.text.json.serialization/jsondictionaryconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
