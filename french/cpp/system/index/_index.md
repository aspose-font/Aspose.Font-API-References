---
title: "classe System::Index"
linktitle: "Index"
second_title: "Aspose.Font pour C++"
description: "Classe System::Index. Représente un indice dans une collection. L'indice peut provenir du début ou de la fin. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe System::SmartPtr pour gérer les objets de ce type en C++."
type: docs
weight: 4300
url: /fr/cpp/system/index/
---
## Index class


Représente un indice dans une collection. L'indice peut provenir du début ou de la fin. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe [System::SmartPtr](../smartptr/) pour gérer les objets de ce type.

```cpp
class Index : public System::Details::BoxableObjectBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Equals](./equals/)(const Index\&) const | Détermine si l'instance actuelle et le [Index](./) spécifié représentent la même position. |
| static [FromEnd](./fromend/)(int32_t) | Crée un [Index](./) qui est relatif à la fin de la collection. |
| static [get_End](./get_end/)() | Obtient un objet [Index](./) représentant la fin d'une collection. |
| [get_IsFromEnd](./get_isfromend/)() const | Obtient une valeur indiquant si l'indice provient de la fin. |
| static [get_Start](./get_start/)() | Obtient un objet [Index](./) représentant le début d'une collection. |
| [get_Value](./get_value/)() const | Obtient la valeur de l'index. |
| [GetHashCode](./gethashcode/)() const | Renvoie un code de hachage pour l'index actuel. |
| [GetOffset](./getoffset/)(int32_t) const | Convertit le [Index](./) actuel en un décalage depuis le début d'une collection avec la longueur spécifiée. |
| [Index](./index/)() | Construit une instance qui représente le début d'une collection. |
| [Index](./index/)(int32_t) | Construit une instance qui représente la position spécifiée depuis le début d'une collection. |
| [Index](./index/)(int32_t, bool) | Construit une instance qui représente l'index spécifié. |
## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
