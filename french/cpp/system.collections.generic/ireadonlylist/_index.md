---
title: "System::Collections::Generic::IReadOnlyList classe"
linktitle: "IReadOnlyList"
second_title: "Aspose.Font pour C++"
description: "System::Collections::Generic::IReadOnlyList classe. Interface d'un conteneur indexé en lecture seule d'éléments. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour la transmettre aux fonctions en argument en C++."
type: docs
weight: 3000
url: /fr/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


Interface d'un conteneur indexé en lecture seule d'éléments. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour la transmettre aux fonctions en argument.

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| Paramètre | Description |
| --- | --- |
| T | Type d'élément. |
## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | Obtient l'élément à l'index spécifié. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [BaseType](./basetype/) | Informations RTTI. |
| [ThisType](./thistype/) | Ce type. |
| [ValueType](./valuetype/) | Type valeur. |

## Voir aussi

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
