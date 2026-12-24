---
title: "System::Text::Json::Serialization::Converters::ICollectionOfTConverter Klasse"
linktitle: "ICollectionOfTConverter"
second_title: "Aspose.Font für C++"
description: "Wie verwendet man die System::Text::Json::Serialization::Converters::ICollectionOfTConverter Klasse in C++."
type: docs
weight: 1600
url: /de/cpp/system.text.json.serialization.converters/icollectionoftconverter/
---
## ICollectionOfTConverter class




```cpp
template<typename TCollection,typename TElement>class ICollectionOfTConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<TCollection, TElement>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
## Siehe auch

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
