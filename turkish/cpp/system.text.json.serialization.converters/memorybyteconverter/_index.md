---
title: "System::Text::Json::Serialization::Converters::MemoryByteConverter sınıfı"
linktitle: "MemoryByteConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::MemoryByteConverter sınıfını nasıl kullanılır?"
type: docs
weight: 3800
url: /tr/cpp/system.text.json.serialization.converters/memorybyteconverter/
---
## MemoryByteConverter class




```cpp
class MemoryByteConverter : public System::Text::Json::Serialization::JsonConverter<Memory<uint8_t>>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Memory\<uint8_t\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ayrıca Bakınız

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
