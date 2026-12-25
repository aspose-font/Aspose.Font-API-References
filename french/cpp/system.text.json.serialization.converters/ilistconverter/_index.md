---
title: "System::Text::Json::Serialization::Converters::IListConverter classe"
linktitle: "IListConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::IListConverter en C++."
type: docs
weight: 2200
url: /fr/cpp/system.text.json.serialization.converters/ilistconverter/
---
## IListConverter class




```cpp
template<typename TCollection>class IListConverter : public System::Text::Json::Serialization::JsonCollectionConverter<TCollection, System::SharedPtr<Object>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
## Voir aussi

* Class [JsonCollectionConverter](../../system.text.json.serialization/jsoncollectionconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
