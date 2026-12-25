---
title: "Classe System::Text::Json::Serialization::Converters::IDictionaryOfTKeyTValueConverter"
linktitle: "IDictionaryOfTKeyTValueConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::IDictionaryOfTKeyTValueConverter in C++."
type: docs
weight: 1800
url: /it/cpp/system.text.json.serialization.converters/idictionaryoftkeytvalueconverter/
---
## IDictionaryOfTKeyTValueConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class IDictionaryOfTKeyTValueConverter : public System::Text::Json::Serialization::Converters::DictionaryDefaultConverter<TDictionary, TKey, TValue>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
## Vedi anche

* Class [DictionaryDefaultConverter](../dictionarydefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
