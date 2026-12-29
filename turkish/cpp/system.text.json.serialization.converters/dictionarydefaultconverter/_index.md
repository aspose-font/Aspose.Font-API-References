---
title: "System::Text::Json::Serialization::Converters::DictionaryDefaultConverter sınıfı"
linktitle: "DictionaryDefaultConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::DictionaryDefaultConverter sınıfını nasıl kullanılır?"
type: docs
weight: 1100
url: /tr/cpp/system.text.json.serialization.converters/dictionarydefaultconverter/
---
## DictionaryDefaultConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class DictionaryDefaultConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, TKey, TValue>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
## Ayrıca Bakınız

* Class [JsonDictionaryConverter< TDictionary, TKey, TValue >](../../system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
