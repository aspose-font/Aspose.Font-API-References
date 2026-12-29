---
title: "Classe System::Memory"
linktitle: "Memory"
second_title: "Aspose.Font pour C++"
description: "Classe System::Memory. Représente un segment de mémoire mutable soutenu par un tableau en C++."
type: docs
weight: 5000
url: /fr/cpp/system/memory/
---
## Memory class


Représente un segment mémoire mutable soutenu par un tableau.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Copie le contenu de cette mémoire vers la mémoire de destination. |
| static [get_Empty](./get_empty/)() | Obtient une instance vide de [Memory](./). |
| [get_Span](./get_span/)() const | Obtient un span qui représente la mémoire actuelle. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | Convertit implicitement [Memory](./) en [ReadOnlyMemory](../readonlymemory/). |
| [Slice](./slice/)(int32_t, int32_t) const | Crée une tranche de la mémoire actuelle. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Crée une instance de [Memory](./) à partir du tableau spécifié. |
| [ToString](./tostring/)() const | Convertit la mémoire de caractères en une représentation sous forme de chaîne. |
| [ToString](./tostring/)() const | Convertit la mémoire ordinaire en une représentation sous forme de chaîne. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Tente de copier le contenu de cette mémoire vers la mémoire de destination. |
## Remarques


Expose un span sur la région du tableau et prend en charge le découpage et la copie.
## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
