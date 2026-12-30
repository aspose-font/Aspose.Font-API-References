---
title: "System::Text::Json::Serialization::Converters::IListConverter Klasse"
linktitle: "IListConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::Converters::IListConverter Klasse in C++ verwendet."
type: docs
weight: 2200
url: /de/cpp/system.text.json.serialization.converters/ilistconverter/
---
## IListConverter class




```cpp
template<typename TCollection>class IListConverter : public System::Text::Json::Serialization::JsonCollectionConverter<TCollection, System::SharedPtr<Object>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
## Siehe auch

* Class [JsonCollectionConverter](../../system.text.json.serialization/jsoncollectionconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
