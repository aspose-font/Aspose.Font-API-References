---
title: "System::Text::Json::Serialization::Converters::ArrayConverter Klasse"
linktitle: "ArrayConverter"
second_title: "Aspose.Font für C++"
description: "Wie man System::Text::Json::Serialization::Converters::ArrayConverter Klasse in C++ verwendet."
type: docs
weight: 100
url: /de/cpp/system.text.json.serialization.converters/arrayconverter/
---
## ArrayConverter class




```cpp
template<typename TCollection,typename TElement>class ArrayConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<System::SharedPtr<Array<TElement>>, TElement>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_IsConvertibleCollection](./get_isconvertiblecollection/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
## Siehe auch

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
