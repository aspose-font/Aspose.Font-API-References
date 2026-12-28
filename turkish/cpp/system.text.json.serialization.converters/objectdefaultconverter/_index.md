---
title: "System::Text::Json::Serialization::Converters::ObjectDefaultConverter sınıfı"
linktitle: "ObjectDefaultConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::ObjectDefaultConverter sınıfını nasıl kullanılır?"
type: docs
weight: 4100
url: /tr/cpp/system.text.json.serialization.converters/objectdefaultconverter/
---
## ObjectDefaultConverter class




```cpp
template<typename T>class ObjectDefaultConverter : public System::Text::Json::Serialization::JsonObjectConverter<T>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| static [PopulatePropertiesFastPath](./populatepropertiesfastpath/)(System::SharedPtr\<Object\>, System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>, Utf8JsonReader\&, ReadStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
## Ayrıca Bakınız

* Class [JsonObjectConverter](../../system.text.json.serialization/jsonobjectconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
