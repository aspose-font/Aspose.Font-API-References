---
title: "System::Text::Json::Serialization::Converters::ObjectDefaultConverter Klasse"
linktitle: "ObjectDefaultConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::Converters::ObjectDefaultConverter Klasse in C++ verwendet."
type: docs
weight: 4100
url: /de/cpp/system.text.json.serialization.converters/objectdefaultconverter/
---
## ObjectDefaultConverter class




```cpp
template<typename T>class ObjectDefaultConverter : public System::Text::Json::Serialization::JsonObjectConverter<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| static [PopulatePropertiesFastPath](./populatepropertiesfastpath/)(System::SharedPtr\<Object\>, System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>, Utf8JsonReader\&, ReadStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
## Siehe auch

* Class [JsonObjectConverter](../../system.text.json.serialization/jsonobjectconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
