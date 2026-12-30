---
title: "System::Text::Json::Serialization::Converters::UInt16Converter Klasse"
linktitle: "UInt16Converter"
second_title: "Aspose.Font für C++"
description: "Wie verwendet man die System::Text::Json::Serialization::Converters::UInt16Converter Klasse in C++."
type: docs
weight: 5200
url: /de/cpp/system.text.json.serialization.converters/uint16converter/
---
## UInt16Converter class




```cpp
class UInt16Converter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<uint16_t>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [UInt16Converter](./uint16converter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, uint16_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, uint16_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, uint16_t, JsonNumberHandling) override |  |
## Siehe auch

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
