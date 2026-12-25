---
title: "Classe System::Text::Json::Serialization::Converters::ArrayConverter"
linktitle: "ArrayConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::ArrayConverter en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.json.serialization.converters/arrayconverter/
---
## ArrayConverter class




```cpp
template<typename TCollection,typename TElement>class ArrayConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<System::SharedPtr<Array<TElement>>, TElement>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_IsConvertibleCollection](./get_isconvertiblecollection/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
## Voir aussi

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
