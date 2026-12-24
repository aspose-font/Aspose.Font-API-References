---
title: "classe System::Text::Json::Serialization::ConfigurationList"
linktitle: "ConfigurationList"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::ConfigurationList en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | Obtient l'itérateur pointant vers le premier élément (le cas échéant) de la collection. |
| [begin](./begin/)() const | Obtient l'itérateur pointant vers le premier élément (le cas échéant) de l'instance const-qualified de la collection. |
| [cbegin](./cbegin/)() const | Obtient l'itérateur pointant vers le premier élément const-qualified (le cas échéant) de la collection. |
| [cend](./cend/)() const | Obtient l'itérateur pointant juste après le dernier élément const-qualified (le cas échéant) de la collection. |
| [Clear](./clear/)() override | Supprime tous les éléments de la collection. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | Obtient un itérateur pointant juste après le dernier élément (le cas échéant) de la collection. |
| [end](./end/)() const | Obtient un itérateur pointant juste après le dernier élément (le cas échéant) de l'instance qualifiée const de la collection. |
| [get_Count](./get_count/)() const override | Obtient le nombre d'éléments dans la collection. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Vérifie si la collection est en lecture seule. |
| [GetEnumerator](./getenumerator/)() override | Obtient l'énumérateur. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | Obtient l'index de la première apparition de l'élément dans le conteneur. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Obtient un itérateur pointant vers le premier élément (le cas échéant) de l'instance qualifiée const de la collection. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Obtient l'itérateur pointant vers le premier élément (le cas échéant) de la collection. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Obtient un itérateur pointant juste après le dernier élément (le cas échéant) de l'instance qualifiée const de la collection. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Obtient un itérateur pointant juste après le dernier élément (le cas échéant) de la collection. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [const_iterator](./const_iterator/) | Type d'itérateur constant. |
| [iterator](./iterator/) | Type d'itérateur. |
| [iterator_holder_type](./iterator_holder_type/) | Un type de collection dont les types d'itérateur sont utilisés comme types d'itérateur dans la collection actuelle. |
| [virtualized_iterator](./virtualized_iterator/) | Type virtualisé. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Type d'élément virtualisé. |
## Voir aussi

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
