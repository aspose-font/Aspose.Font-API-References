---
title: "classe System::ReadOnlyMemory"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font pour C++"
description: "Classe System::ReadOnlyMemory. Représente un segment de mémoire en lecture seule soutenu par un tableau en C++."
type: docs
weight: 6000
url: /fr/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Représente un segment mémoire en lecture seule soutenu par un tableau.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| static [get_Empty](./get_empty/)() | Obtient une instance vide de [ReadOnlyMemory](./). |
| [get_Span](./get_span/)() const | Obtient une tranche en lecture seule qui représente la mémoire actuelle. |
| [Slice](./slice/)(int32_t, int32_t) const | Crée une tranche de la mémoire en lecture seule actuelle. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Crée une instance de [ReadOnlyMemory](./) à partir du tableau spécifié. |
| [ToString](./tostring/)() const | Convertit la mémoire en lecture seule de caractères en une représentation sous forme de chaîne. |
| [ToString](./tostring/)() const | Convertit la mémoire en lecture seule ordinaire en une représentation sous forme de chaîne. |
## Remarques


Expose une tranche en lecture seule sur la région du tableau et prend en charge le découpage.
## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
