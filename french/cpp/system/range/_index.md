---
title: "Classe System::Range"
linktitle: "Range"
second_title: "Aspose.Font pour C++"
description: "Classe System::Range. Représente une plage avec un indice de début et de fin. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe System::SmartPtr pour gérer les objets de ce type en C++."
type: docs
weight: 5900
url: /fr/cpp/system/range/
---
## Range class


Représente une plage avec un indice de début et de fin. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe [System::SmartPtr](../smartptr/) pour gérer les objets de ce type.

```cpp
class Range : public System::Details::BoxableObjectBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | Crée une plage qui commence au début de la collection et se termine à l'indice de fin spécifié. |
| [Equals](./equals/)(const Range\&) const | Détermine si la plage actuelle est égale à la plage spécifiée. |
| static [get_All](./get_all/)() | Renvoie un [Range](./) qui représente l’ensemble complet. |
| [get_End](./get_end/)() const | Obtient l’indice End. |
| [get_Start](./get_start/)() const | Obtient l’indice Start. |
| [GetHashCode](./gethashcode/)() const | Renvoie un code de hachage pour la plage actuelle. |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | Calcule le décalage de départ basé sur zéro et la longueur pour la longueur de collection spécifiée. |
| [Range](./range/)() | Construit une plage vide. |
| [Range](./range/)(const Index\&, const Index\&) | Construit un [Range](./) à partir des indices de départ et de fin spécifiés. |
| static [StartAt](./startat/)(const Index\&) | Crée une plage qui commence à l’indice de départ spécifié et s’étend jusqu’à la fin de la collection. |
## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
