---
title: "Classe System::Collections::IListImplValueType"
linktitle: "IListImplValueType"
second_title: "Aspose.Font pour C++"
description: "Classe System::Collections::IListImplValueType. Stub qui implémente l'interface System::Collections::IList sur l'objet System::Collections::Generic::List. Implémentation pour les types valeur en C++."
type: docs
weight: 1300
url: /fr/cpp/system.collections/ilistimplvaluetype/
---
## IListImplValueType class


Stub qui implémente l'interface [System::Collections::IList](../ilist/) sur l'objet [System::Collections::Generic::List](../../system.collections.generic/list/). Implémentation pour les types valeur.

```cpp
template<typename T>class IListImplValueType : public virtual System::Collections::IList
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Add](./add/)(SharedPtr\<System::Object\>) override | Ajoute un élément à la fin de la liste. |
| [Clear](./clear/)() override | Supprime tous les éléments. |
| [Contains](./contains/)(SharedPtr\<System::Object\>) const override | Vérifie si l'élément est présent dans la liste. |
| [get_Count](./get_count/)() const override | Implémentation des méthodes [ICollection.get_Count()](../icollection/get_count/) Obtient le nombre d'éléments dans la collection. |
| [GetEnumerator](./getenumerator/)() override | Implémentation de [IEnumerable.GetEnumerator()](../ienumerable/getenumerator/) Retourne un énumérateur qui parcourt une collection. |
| [idx_get](./idx_get/)(int, int) const override | Obtient l'élément à l'index spécifié. |
| [IListImplValueType](./ilistimplvaluetype/)(System::SharedPtr\<System::Collections::Generic::IList\<T\>\>) | Crée une nouvelle instance d'objet. |
| [IndexOf](./indexof/)(System::SharedPtr\<System::Object\>) const override | Obtient l'index de la première apparition de l'élément dans le conteneur. |
| [Insert](./insert/)(int, System::SharedPtr\<System::Object\>) override | Insère un élément à la position spécifiée, en décalant les autres éléments. |
| [Remove](./remove/)(SharedPtr\<System::Object\>) override | Supprime la première occurrence d'un élément spécifique de la liste. |
| [RemoveAt](./removeat/)(int) override | Supprime l'élément à la position spécifiée. |
## Voir aussi

* Class [IList](../ilist/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
