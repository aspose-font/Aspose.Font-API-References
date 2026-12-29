---
title: "Metodo System::Buffers::ReadOnlySequence::Slice"
linktitle: "Slice"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::ReadOnlySequence::Slice. Crea una slice della sequenza definita da una posizione di inizio e fine in C++."
type: docs
weight: 1400
url: /it/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


Crea una porzione della sequenza definita da una posizione di inizio e di fine.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| start | const SequencePosition\& | La posizione del primo elemento della slice. |
| end | const SequencePosition\& | La posizione subito dopo l'ultimo elemento della slice. |

### ReturnValue

Un [ReadOnlySequence](../) che rappresenta il sottointervallo richiesto.

## Vedi anche

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


Crea una porzione della sequenza a partire dall'offset fornito.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| start | int64_t | L'offset del primo elemento della slice. |

### ReturnValue

Un [ReadOnlySequence](../) che rappresenta il sottointervallo richiesto.

## Vedi anche

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


Crea una porzione della sequenza definita da un inizio e una lunghezza.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| start | int64_t | L'offset del primo elemento della slice. |
| lunghezza | int64_t | Il numero di elementi nella slice. |

### ReturnValue

Un [ReadOnlySequence](../) che rappresenta il sottointervallo richiesto.

## Vedi anche

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
