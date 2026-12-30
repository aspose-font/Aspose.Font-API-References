---
title: "Classe System::Runtime::InteropServices::MemoryMarshal"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font pour C++"
description: "Classe System::Runtime::InteropServices::MemoryMarshal. Fournit une implémentation du marshaling mémoire. uniquement pour la compatibilité avec le code traduit, car aucun code géré n'est pris en charge du côté C++. Il s'agit d'un type statique sans services d'instance. Vous ne devez jamais créer d'instances de celui‑ci par quelque moyen que ce soit en C++."
type: docs
weight: 200
url: /fr/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Fournit une implémentation du marshaling mémoire uniquement pour la compatibilité avec le code traduit, car aucun code géré n’est pris en charge du côté C++. Il s’agit d’un type statique sans services d’instance. Vous ne devez jamais créer d’instances de ce type, quel que soit le moyen.

```cpp
class MemoryMarshal
```

## Méthodes

| Méthode | Description |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Convertit un [Span](../../system/span/) d'un type primitif T en [Span](../../system/span/) d'octets. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | Convertit un [ReadOnlyMemory](../../system/readonlymemory/) en [Memory](../../system/memory/) mutable. |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Convertit un [Span](../../system/span/) d'un type primitif TFrom en un autre type primitif TTo. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Obtient une référence au premier élément du span spécifié. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Obtient une référence au premier élément du span en lecture seule spécifié. |
## Voir aussi

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
