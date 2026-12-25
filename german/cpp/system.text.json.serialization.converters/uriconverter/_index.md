---
title: "System::Text::Json::Serialization::Converters::UriConverter Klasse"
linktitle: "UriConverter"
second_title: "Aspose.Font für C++"
description: "Wie man System::Text::Json::Serialization::Converters::UriConverter Klasse in C++ verwendet."
type: docs
weight: 5600
url: /de/cpp/system.text.json.serialization.converters/uriconverter/
---
## UriConverter class




```cpp
class UriConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<System::SharedPtr<Uri>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Uri\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Uri\>, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Siehe auch

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
