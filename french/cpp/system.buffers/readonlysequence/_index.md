---
title: "Classe System::Buffers::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::ReadOnlySequence. Représente une séquence d'éléments qui peut être soutenue soit par un seul bloc de mémoire contigu, soit par une liste chaînée de segments de mémoire contigus en C++."
type: docs
weight: 700
url: /fr/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Représente une séquence d’éléments qui peut être soutenue soit par un seul bloc de mémoire contigu, soit par une liste chaînée de segments de mémoire contigus.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments dans la séquence. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Détermine si la séquence actuelle référence la même plage que la séquence spécifiée. |
| static [get_Empty](./get_empty/)() | Obtient l'instance par défaut (vide) de [ReadOnlySequence](./). |
| [get_End](./get_end/)() const | Obtient la position située juste après le dernier élément de la séquence. |
| [get_First](./get_first/)() const | Obtient le premier bloc mémoire de la séquence. |
| [get_FirstSpan](./get_firstspan/)() const | Obtient le premier bloc mémoire de la séquence sous forme d’une tranche en lecture seule. |
| [get_IsEmpty](./get_isempty/)() const | Détermine si la séquence est vide. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Détermine si la séquence se compose d’un seul bloc mémoire contigu. |
| [get_Length](./get_length/)() const | Obtient le nombre d’éléments dans la séquence. |
| [get_Start](./get_start/)() const | Obtient la position du premier élément de la séquence. |
| [GetHashCode](./gethashcode/)() const | Renvoie un code de hachage pour la séquence actuelle. |
| [GetPosition](./getposition/)(int64_t) const | Obtient la position au décalage basé sur zéro spécifié depuis le début de la séquence. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Obtient la position au décalage basé sur zéro spécifié depuis la position d’origine donnée. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Détermine si la séquence actuelle référence une plage différente de celle de la séquence spécifiée. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Détermine si la séquence actuelle référence la même plage que la séquence spécifiée. |
| [ReadOnlySequence](./readonlysequence/)() | Construit une [ReadOnlySequence](./) vide. |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Construit une séquence à segment unique qui encapsule la mémoire contiguë spécifiée. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Construit une séquence multi‑segments à partir d’une plage définie par une position de début et de fin. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Construit une séquence multi‑segments à partir d’une liste chaînée de segments. |
| [Slice](./slice/)(int64_t) const | Crée une tranche de la séquence commençant au décalage donné. |
| [Slice](./slice/)(int64_t, int64_t) const | Crée une tranche de la séquence définie par un point de départ et une longueur. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Crée une tranche de la séquence définie par un point de départ et une position de fin. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Récupère le bloc mémoire qui contient la position donnée. |
## Champs

| Champ | Description |
| --- | --- |
| static [Empty](./empty/) | L’instance par défaut (vide) de [ReadOnlySequence](./). |
## Typedefs

| Typedef | Description |
| --- | --- |
| [value_type](./value_type/) | Le type d’élément. |

## Voir aussi

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
