---
title: "Classe System::SequencePosition"
linktitle: "SequencePosition"
second_title: "Aspose.Font pour C++"
description: "Classe System::SequencePosition. Représente la position d'un élément dans une séquence. Elle encapsule une référence à un objet segment (généralement détenu par un ReadOnlySequence) et un décalage entier dans ce segment. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe System::SmartPtr pour gérer des objets de ce type en C++."
type: docs
weight: 6300
url: /fr/cpp/system/sequenceposition/
---
## SequencePosition class


Représente la position d'un élément dans une séquence. Elle encapsule une référence à un objet segment (généralement détenu par un ReadOnlySequence) et un décalage entier dans ce segment. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe [System::SmartPtr](../smartptr/) pour gérer des objets de ce type.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Détermine si le [SequencePosition](./) actuel et celui spécifié représentent la même position. |
| [GetHashCode](./gethashcode/)() const | Renvoie un code de hachage pour le [SequencePosition](./) actuel. |
| [GetInteger](./getinteger/)() const | Obtient le décalage entier qui accompagne le segment référencé. |
| [GetObject](./getobject/)() const | Obtient la référence du segment vers lequel cette position pointe. |
| [SequencePosition](./sequenceposition/)() | Construit un [SequencePosition](./) par défaut qui ne fait référence à aucun segment. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Construit un [SequencePosition](./) qui identifie la référence de segment spécifiée. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Construit un [SequencePosition](./) qui identifie la référence de segment spécifiée et un décalage entier à l'intérieur de ce segment. |
## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
