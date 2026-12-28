---
title: "System::Text::Json::Serialization::Converters::JsonObjectConverter sınıfı"
linktitle: "JsonObjectConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::JsonObjectConverter sınıfını nasıl kullanılır."
type: docs
weight: 3300
url: /tr/cpp/system.text.json.serialization.converters/jsonobjectconverter/
---
## JsonObjectConverter class




```cpp
class JsonObjectConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonObject>>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [ReadElementAndSetProperty](./readelementandsetproperty/)(System::SharedPtr\<Object\>, String, Utf8JsonReader\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonObject\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteExtensionDataValue](./writeextensiondatavalue/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonObject\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ayrıca Bakınız

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
