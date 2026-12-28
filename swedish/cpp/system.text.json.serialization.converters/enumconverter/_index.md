---
title: "System::Text::Json::Serialization::Converters::EnumConverter-klass"
linktitle: "EnumConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::EnumConverter-klassen i C++."
type: docs
weight: 1400
url: /sv/cpp/system.text.json.serialization.converters/enumconverter/
---
## EnumConverter class




```cpp
template<typename T>class EnumConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<T>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [EnumConverter](./enumconverter/)(EnumConverterOptions, System::SharedPtr\<JsonNamingPolicy\>, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Se även

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
