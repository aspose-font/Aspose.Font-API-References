---
title: "System::Text::Json::Serialization::Converters::SingleConverter klass"
linktitle: "SingleConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::SingleConverter klass i C++."
type: docs
weight: 4600
url: /sv/cpp/system.text.json.serialization.converters/singleconverter/
---
## SingleConverter class




```cpp
class SingleConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<float>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_IsIeeeFloatingPointConverter](./get_isieeefloatingpointconverter/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [SingleConverter](./singleconverter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, float, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, float, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, float, JsonNumberHandling) override |  |
## Se även

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
