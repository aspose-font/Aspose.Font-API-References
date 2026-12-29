---
title: "System::Buffers::ReadOnlySequence::TryGet method"
linktitle: "TryGet"
second_title: "Aspose.Font pour C++"
description: "System::Buffers::ReadOnlySequence::TryGet method. Récupère le bloc mémoire contenant la position donnée en C++."
type: docs
weight: 1500
url: /fr/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Récupère le bloc mémoire qui contient la position donnée.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| position | SequencePosition\& | En entrée, une position identifiant un segment. En sortie, mise à jour vers la position du premier élément du segment suivant (si **advance** est vrai), ou laissée à la fin de la mémoire retournée sinon. |
| mémoire | ReadOnlyMemory\<T\>\& | Lorsque cette méthode retourne, elle contient le bloc mémoire commençant à la position donnée. |
| avancer | bool | Vrai pour avancer la position au segment suivant après la lecture. |

### ReturnValue

Vrai si un segment a été trouvé et que **memory** a été remplie ; sinon, faux.

## Voir aussi

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
