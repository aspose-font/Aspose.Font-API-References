---
title: "System::Buffers::ReadOnlySequence::ReadOnlySequence Konstruktor"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ReadOnlySequence::ReadOnlySequence Konstruktor. Erstellt eine leere ReadOnlySequence in C++."
type: docs
weight: 100
url: /de/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Erstellt eine leere [ReadOnlySequence](../).

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## Siehe auch

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Konstruiert eine einsegmentige Sequenz, die den angegebenen zusammenhängenden Speicher umschließt.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Speicher | const ReadOnlyMemory\<T\>\& | Der Speicherblock, der als einsegmentige Sequenz eingewrappt werden soll. |

## Siehe auch

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Konstruiert eine mehrsegmentige Sequenz aus einem Bereich, der durch eine Start‑ und Endposition definiert ist.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Start | const SequencePosition\& | Die Position des ersten Elements. |
| end | const SequencePosition\& | Die Position unmittelbar nach dem letzten Element. |

## Siehe auch

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Konstruiert eine mehrsegmentige Sequenz aus einer verketteten Liste von Segmenten.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Das erste Segment der Sequenz. |
| startIndex | int32_t | Der Versatz des ersten Elements innerhalb von **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Das letzte Segment der Sequenz. |
| endIndex | int32_t | Der Versatz ein Element nach dem letzten Element innerhalb **endSegment**. |

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
