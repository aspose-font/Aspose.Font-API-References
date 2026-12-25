---
title: "System::Text::Json::Serialization::Converters::Int16Converter class"
linktitle: "Int16Converter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::Converters::Int16Converter Klasse in C++ verwendet."
type: docs
weight: 2400
url: /de/cpp/system.text.json.serialization.converters/int16converter/
---
## Int16Converter class




```cpp
class Int16Converter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<int16_t>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Int16Converter](./int16converter/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, int16_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, int16_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, int16_t, JsonNumberHandling) override |  |
## Siehe auch

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
