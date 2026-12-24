---
title: "System::Text::Json::Serialization::Converters::SingleConverter Klasse"
linktitle: "SingleConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::Serialization::Converters::SingleConverter in C++ verwendet."
type: docs
weight: 4600
url: /de/cpp/system.text.json.serialization.converters/singleconverter/
---
## SingleConverter class




```cpp
class SingleConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<float>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_IsIeeeFloatingPointConverter](./get_isieeefloatingpointconverter/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [SingleConverter](./singleconverter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, float, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, float, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, float, JsonNumberHandling) override |  |
## Siehe auch

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
