---
title: "System::Text::Json::Serialization::Converters::DateTimeOffsetConverter klass"
linktitle: "DateTimeOffsetConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::DateTimeOffsetConverter klass i C++."
type: docs
weight: 800
url: /sv/cpp/system.text.json.serialization.converters/datetimeoffsetconverter/
---
## DateTimeOffsetConverter class




```cpp
class DateTimeOffsetConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<DateTimeOffset>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, DateTimeOffset, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, DateTimeOffset, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Se även

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
