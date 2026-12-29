---
title: "classe System::Collections::Generic::IReadOnlyDictionary"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font pour C++"
description: "classe System::Collections::Generic::IReadOnlyDictionary. Interface pour les conteneurs de type dictionnaire en lecture seule. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le passer aux fonctions en tant qu'argument en C++."
type: docs
weight: 2900
url: /fr/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


Interface pour les conteneurs de type dictionnaire en lecture seule. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le passer aux fonctions en tant qu'argument.

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| Paramètre | Description |
| --- | --- |
| TKey | Type de clé. |
| TValue | Type valeur. |
## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | Informations RTTI. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | Fonction d'accès. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | Recherche la valeur et la récupère si elle est trouvée. |

## Voir aussi

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
