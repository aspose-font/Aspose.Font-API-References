---
title: "Classe System::Text::Json::Serialization::Converters::IListConverter"
linktitle: "IListConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::IListConverter in C++."
type: docs
weight: 2200
url: /it/cpp/system.text.json.serialization.converters/ilistconverter/
---
## IListConverter class




```cpp
template<typename TCollection>class IListConverter : public System::Text::Json::Serialization::JsonCollectionConverter<TCollection, System::SharedPtr<Object>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
## Vedi anche

* Class [JsonCollectionConverter](../../system.text.json.serialization/jsoncollectionconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
