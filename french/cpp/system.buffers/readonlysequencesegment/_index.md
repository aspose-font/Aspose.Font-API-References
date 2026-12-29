---
title: "System::Buffers::ReadOnlySequenceSegment class"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::ReadOnlySequenceSegment. Représente un nœud de liste chaînée qui contient un segment de mémoire contigu unique participant à un ReadOnlySequence<T> multi-segments en C++."
type: docs
weight: 800
url: /fr/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Représente un nœud de liste chaînée qui contient un segment de mémoire contigu unique participant à un [ReadOnlySequence<T>](../readonlysequence/) multi-segments.

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments détenus par le segment. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [get_Memory](./get_memory/)() const | Obtient la mémoire contiguë détenue par ce segment. |
| [get_Next](./get_next/)() const | Obtient le segment suivant dans la séquence. |
| [get_RunningIndex](./get_runningindex/)() const | Obtient l'index du premier élément de ce segment dans la séquence globale. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Construit un segment vide. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Construit un segment enveloppant le bloc mémoire fourni. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Définit la mémoire contiguë détenue par ce segment. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Définit le segment suivant dans la séquence. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Définit l'index du premier élément de ce segment dans la séquence globale. |

## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
