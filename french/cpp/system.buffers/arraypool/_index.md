---
title: "classe System::Buffers::ArrayPool"
linktitle: "ArrayPool"
second_title: "Aspose.Font pour C++"
description: "classe System::Buffers::ArrayPool. Fournit un pool thread‑safe pour réutiliser des instances de tableaux gérés (ArrayPtr<T>) en C++."
type: docs
weight: 200
url: /fr/cpp/system.buffers/arraypool/
---
## ArrayPool class


Fournit un pool thread‑safe pour réutiliser des instances de tableaux gérés ([ArrayPtr<T>](../../system/arrayptr/)).

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments détenus par les tableaux mis en pool. |
## Méthodes

| Méthode | Description |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Crée une instance de [ArrayPool](./). |
| static [Create](./create/)(int32_t, int32_t) | Crée une nouvelle instance de pool avec des options de configuration personnalisées. |
| static [get_Shared](./get_shared/)() | Récupère l'instance du pool partagé à l'échelle du processus. L'instance est créée paresseusement lors du premier accès et configurée avec les options par défaut. |
| [Rent](./rent/)(int32_t) | Obtient un tampon d'au moins **minimumLength** de longueur. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Retourne un tampon précédemment loué au pool. |

## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
