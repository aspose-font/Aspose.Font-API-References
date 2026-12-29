---
title: "System::Text::Json::Serialization::Converters::IDictionaryOfTKeyTValueConverter-klass"
linktitle: "IDictionaryOfTKeyTValueConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::IDictionaryOfTKeyTValueConverter-klass i C++."
type: docs
weight: 1800
url: /sv/cpp/system.text.json.serialization.converters/idictionaryoftkeytvalueconverter/
---
## IDictionaryOfTKeyTValueConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class IDictionaryOfTKeyTValueConverter : public System::Text::Json::Serialization::Converters::DictionaryDefaultConverter<TDictionary, TKey, TValue>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
## Se även

* Class [DictionaryDefaultConverter](../dictionarydefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
