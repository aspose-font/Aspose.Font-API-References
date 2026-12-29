---
title: "System::Text::Json::Serialization::Converters::ISetOfTConverter classe"
linktitle: "ISetOfTConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser System::Text::Json::Serialization::Converters::ISetOfTConverter classe en C++."
type: docs
weight: 2700
url: /fr/cpp/system.text.json.serialization.converters/isetoftconverter/
---
## ISetOfTConverter class




```cpp
template<typename TCollection,typename TElement>class ISetOfTConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<TCollection, TElement>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
## Voir aussi

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
