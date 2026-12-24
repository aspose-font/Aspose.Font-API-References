---
title: "System::Text::Json::Serialization::Converters::IListOfTConverter Klasse"
linktitle: "IListOfTConverter"
second_title: "Aspose.Font für C++"
description: "Wie verwendet man die System::Text::Json::Serialization::Converters::IListOfTConverter Klasse in C++."
type: docs
weight: 2300
url: /de/cpp/system.text.json.serialization.converters/ilistoftconverter/
---
## IListOfTConverter class




```cpp
template<typename TCollection,typename TElement>class IListOfTConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<TCollection, TElement>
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
