---
title: "Espace de noms System::Buffers"
linktitle: "System::Buffers"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser l’espace de noms System::Buffers en C++."
type: docs
weight: 2800
url: /fr/cpp/system.buffers/
---



## Classes

| Classe | Description |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | Représente un puits de sortie basé sur le tas et soutenu par un tableau, dans lequel les données peuvent être écrites. |
| [ArrayPool](./arraypool/) | Fournit un pool thread-safe pour réutiliser les instances de tableau gérées ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | Fournit des méthodes d’aide de style extension pour travailler avec des tampons. |
| [IBufferWriter](./ibufferwriter/) | Représente un puits de données, dans lequel un consommateur peut écrire des données. Les objets de cette classe ne doivent être alloués qu’en utilisant la fonction [System::MakeObject()](../system/makeobject/). Ne créez jamais d’instance de ce type sur la pile ou en utilisant l’opérateur new, car cela entraînera des erreurs d’exécution et/ou des échecs d’assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../system/smartptr/) et utilisez ce pointeur pour le transmettre aux fonctions en tant qu’argument. |
| [MemoryHandle](./memoryhandle/) | Représente un handle vers un bloc de mémoire. |
| [MemoryManager](./memorymanager/) | Fournit une abstraction pour la gestion des blocs de mémoire. |
| [ReadOnlySequence](./readonlysequence/) | Représente une séquence d’éléments qui peut être soutenue soit par un seul bloc de mémoire contigu, soit par une liste chaînée de segments de mémoire contigus. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | Représente un nœud de liste chaînée contenant un seul segment de mémoire contigu participant à une [ReadOnlySequence<T>](./readonlysequence/) multi-segments. |
| [SearchValues](./searchvalues/) | Fournit un ensemble immuable et en lecture seule de valeurs optimisé pour une recherche efficace. Les valeurs sont stockées dans un ensemble de hachage, de sorte que [Contains()](./searchvalues/contains/) effectue une recherche moyenne en O(1). |
| [StandardFormat](./standardformat/) | Représente un spécificateur de format standard avec une précision optionnelle. Il encapsule un symbole de format (un caractère unique, par ex. 'D', 'X', 'O' ou '\0' pour le format par défaut) et une précision optionnelle dans la plage [0, 99]. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N’utilisez jamais la classe [System::SmartPtr](../system/smartptr/) pour gérer les objets de ce type. |
## Enums

| Énumération | Description |
| --- | --- |
| [OperationStatus](./operationstatus/) | Représente l’état d’une opération qui traite un tampon. |
