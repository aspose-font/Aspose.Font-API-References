---
title: "System::Text::Json::Serialization::Converters::ICollectionOfTConverter klass"
linktitle: "ICollectionOfTConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::ICollectionOfTConverter klass i C++."
type: docs
weight: 1600
url: /sv/cpp/system.text.json.serialization.converters/icollectionoftconverter/
---
## ICollectionOfTConverter class




```cpp
template<typename TCollection,typename TElement>class ICollectionOfTConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<TCollection, TElement>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
## Se även

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
