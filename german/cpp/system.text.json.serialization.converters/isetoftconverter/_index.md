---
title: "System::Text::Json::Serialization::Converters::ISetOfTConverter Klasse"
linktitle: "ISetOfTConverter"
second_title: "Aspose.Font für C++"
description: "Wie man System::Text::Json::Serialization::Converters::ISetOfTConverter Klasse in C++ verwendet."
type: docs
weight: 2700
url: /de/cpp/system.text.json.serialization.converters/isetoftconverter/
---
## ISetOfTConverter class




```cpp
template<typename TCollection,typename TElement>class ISetOfTConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<TCollection, TElement>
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
