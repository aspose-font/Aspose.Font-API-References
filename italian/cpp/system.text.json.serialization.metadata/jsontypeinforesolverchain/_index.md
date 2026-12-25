---
title: "Classe System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain"
linktitle: "JsonTypeInfoResolverChain"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain in C++."
type: docs
weight: 1800
url: /it/cpp/system.text.json.serialization.metadata/jsontypeinforesolverchain/
---
## JsonTypeInfoResolverChain class




```cpp
class JsonTypeInfoResolverChain : public System::Text::Json::Serialization::ConfigurationList<System::SharedPtr<IJsonTypeInfoResolver>>,
                                  public System::Text::Json::Serialization::Metadata::IJsonTypeInfoResolver,
                                  public System::Text::Json::Serialization::Metadata::IBuiltInJsonTypeInfoResolver
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [AddFlattened](./addflattened/)(System::SharedPtr\<IJsonTypeInfoResolver\>) |  |
| [get_IsReadOnly](./get_isreadonly/)() const override | Verifica se la collezione è di sola lettura. |
| [GetTypeInfo](./gettypeinfo/)(const TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [JsonTypeInfoResolverChain](./jsontypeinforesolverchain/)() |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [ToString](./tostring/)() const override | Analogo del metodo C# [Object.ToString()](../../system/object/tostring/). Consente di convertire oggetti personalizzati in stringa. |
## Vedi anche

* Class [ConfigurationList](../../system.text.json.serialization/configurationlist/)
* Class [IJsonTypeInfoResolver](../ijsontypeinforesolver/)
* Class [IBuiltInJsonTypeInfoResolver](../ibuiltinjsontypeinforesolver/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
