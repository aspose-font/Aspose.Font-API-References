---
title: "classe System::Buffers::SearchValues"
linktitle: "SearchValues"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::SearchValues. Fournit un ensemble immuable et en lecture seule de valeurs optimisé pour une recherche efficace. Les valeurs sont stockées dans un ensemble de hachage, de sorte que Contains() effectue une recherche moyenne en O(1) en C++."
type: docs
weight: 900
url: /fr/cpp/system.buffers/searchvalues/
---
## SearchValues class


Fournit un ensemble immuable et en lecture seule de valeurs optimisé pour une recherche efficace. Les valeurs sont stockées dans un ensemble de hachage, de sorte que [Contains()](./contains/) effectue une recherche moyenne en O(1).

```cpp
template<typename T>class SearchValues : public System::Object
```


| Paramètre | Description |
| --- | --- |
| T | Le type des valeurs à rechercher. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [Contains](./contains/)(T) const | Détermine si la valeur spécifiée est contenue dans l'ensemble. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Crée une instance de [SearchValues](./) à partir de l'ensemble de valeurs spécifié. |
| [SearchValues](./searchvalues/)() | Construit une instance vide de [SearchValues](./). |

## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
