---
title: "Costruttore System::Buffers::ReadOnlySequence::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font per C++"
description: "Costruttore System::Buffers::ReadOnlySequence::ReadOnlySequence. Costruisce un ReadOnlySequence vuoto in C++."
type: docs
weight: 100
url: /it/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Costruisce un [ReadOnlySequence](../) vuoto.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## Vedi anche

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Crea una sequenza a segmento singolo che avvolge la memoria contigua specificata.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| memoria | const ReadOnlyMemory\<T\>\& | Il blocco di memoria da avvolgere come sequenza a segmento singolo. |

## Vedi anche

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Crea una sequenza multi-segmento da un intervallo definito da una posizione di inizio e di fine.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| start | const SequencePosition\& | La posizione del primo elemento. |
| end | const SequencePosition\& | La posizione subito dopo l'ultimo elemento. |

## Vedi anche

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Crea una sequenza multi-segmento da un elenco collegato di segmenti.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Il primo segmento della sequenza. |
| startIndex | int32_t | L'offset del primo elemento all'interno di **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | L'ultimo segmento della sequenza. |
| endIndex | int32_t | L'offset subito dopo l'ultimo elemento all'interno di **endSegment**. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
