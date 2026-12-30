---
title: "System::Text::Json::Serialization::Converters::GuidConverter sınıfı"
linktitle: "GuidConverter"
second_title: "Aspose.Font C++ için"
description: "C++'da System::Text::Json::Serialization::Converters::GuidConverter sınıfını nasıl kullanılır?"
type: docs
weight: 1500
url: /tr/cpp/system.text.json.serialization.converters/guidconverter/
---
## GuidConverter class




```cpp
class GuidConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Guid>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Guid, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Guid, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Ayrıca Bakınız

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
