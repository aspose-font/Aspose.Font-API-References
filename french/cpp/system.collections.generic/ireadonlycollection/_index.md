---
title: "classe System::Collections::Generic::IReadOnlyCollection"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font pour C++"
description: "Classe System::Collections::Generic::IReadOnlyCollection. Interface d'une collection en lecture seule d'éléments. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject() . Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le passer aux fonctions en tant qu'argument en C++."
type: docs
weight: 2800
url: /fr/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


Interface d'une collection en lecture seule d'éléments. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/) . Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans le pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le passer aux fonctions en tant qu'argument.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [get_Count](./get_count/)() const | Obtient le nombre d'éléments dans la collection. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [ThisType](./thistype/) | Nom du type de collection. |
| [ValueType](./valuetype/) | Informations RTTI. |

## Voir aussi

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
