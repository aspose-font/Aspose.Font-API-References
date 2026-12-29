---
title: "classe System::Buffers::IBufferWriter"
linktitle: "IBufferWriter"
second_title: "Aspose.Font pour C++"
description: "classe System::Buffers::IBufferWriter. Représente un puits de données, dans lequel un consommateur peut écrire des données. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne jamais créer d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînerait des erreurs d'exécution et/ou des échecs d'assertion. Toujours envelopper cette classe dans un pointeur System::SmartPtr et utiliser ce pointeur pour le transmettre aux fonctions en tant qu'argument en C++."
type: docs
weight: 400
url: /fr/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Représente un puits de données, dans lequel un consommateur peut écrire des données. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne jamais créer d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînerait des erreurs d'exécution et/ou des échecs d'assertion. Toujours envelopper cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utiliser ce pointeur pour le transmettre aux fonctions en tant qu'argument.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Paramètre | Description |
| --- | --- |
| T | Le type de l'élément détenu par l'écrivain. |
## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | Notifie l'implémentation de [IBufferWriter](./) que **count** éléments ont été écrits dans la sortie. |
| virtual [GetMemory](./getmemory/)(int32_t) | Renvoie un [Memory](../../system/memory/) qui peut être écrit, et qui est garanti d'avoir au moins **sizeHint** éléments. |
| virtual [GetSpan](./getspan/)(int32_t) | Renvoie un [Span](../../system/span/) qui peut être écrit, et qui est garanti d'avoir au moins **sizeHint** éléments. |

## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
