---
title: "System::Text::Json::Serialization::Converters::DecimalConverter sınıfı"
linktitle: "DecimalConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::DecimalConverter sınıfını nasıl kullanılır."
type: docs
weight: 900
url: /tr/cpp/system.text.json.serialization.converters/decimalconverter/
---
## DecimalConverter class




```cpp
class DecimalConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Decimal>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [DecimalConverter](./decimalconverter/)() |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, JsonNumberHandling) override |  |
## Ayrıca Bakınız

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
