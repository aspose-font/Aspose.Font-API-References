---
title: "constructeur System::Buffers::ReadOnlySequence::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font pour C++"
description: "constructeur System::Buffers::ReadOnlySequence::ReadOnlySequence. Construit un ReadOnlySequence vide en C++."
type: docs
weight: 100
url: /fr/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Construit un [ReadOnlySequence](../) vide.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## Voir aussi

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Construit une séquence à segment unique qui encapsule la mémoire contiguë spécifiée.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| mémoire | const ReadOnlyMemory\<T\>\& | Le bloc de mémoire à encapsuler en tant que séquence à segment unique. |

## Voir aussi

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Construit une séquence multi‑segments à partir d’une plage définie par une position de début et de fin.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| start | const SequencePosition\& | La position du premier élément. |
| end | const SequencePosition\& | La position située juste après le dernier élément. |

## Voir aussi

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Construit une séquence multi‑segments à partir d’une liste chaînée de segments.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Le premier segment de la séquence. |
| startIndex | int32_t | Le décalage du premier élément dans **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Le dernier segment de la séquence. |
| endIndex | int32_t | Le décalage situé juste après le dernier élément dans **endSegment**. |

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
