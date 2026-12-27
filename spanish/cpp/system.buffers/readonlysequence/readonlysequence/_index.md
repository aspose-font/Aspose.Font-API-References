---
title: "System::Buffers::ReadOnlySequence::ReadOnlySequence constructor"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ReadOnlySequence::ReadOnlySequence constructor. Construye una ReadOnlySequence vacía en C++."
type: docs
weight: 100
url: /es/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Construye una [ReadOnlySequence](../) vacía.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## Ver también

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Construye una secuencia de un solo segmento que envuelve la memoria contigua especificada.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| memoria | const ReadOnlyMemory\<T\>\& | El bloque de memoria para envolver como una secuencia de un solo segmento. |

## Ver también

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Construye una secuencia de varios segmentos a partir de un rango definido por una posición de inicio y fin.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| start | const SequencePosition\& | La posición del primer elemento. |
| end | const SequencePosition\& | La posición que sigue al último elemento. |

## Ver también

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Construye una secuencia de varios segmentos a partir de una lista enlazada de segmentos.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | El primer segmento de la secuencia. |
| startIndex | int32_t | El desplazamiento del primer elemento dentro de **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | El último segmento de la secuencia. |
| endIndex | int32_t | El desplazamiento que sigue al último elemento dentro de **endSegment**. |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
