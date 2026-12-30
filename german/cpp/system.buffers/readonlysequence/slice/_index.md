---
title: "System::Buffers::ReadOnlySequence::Slice Methode"
linktitle: "Slice"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ReadOnlySequence::Slice Methode. Erstellt einen Ausschnitt der Sequenz, definiert durch eine Start- und Endposition in C++."
type: docs
weight: 1400
url: /de/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


Erstellt einen Ausschnitt der Sequenz, definiert durch einen Start und eine Endposition.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Start | const SequencePosition\& | Die Position des ersten Elements des Ausschnitts. |
| end | const SequencePosition\& | Die Position ein Element nach dem letzten Element des Ausschnitts. |

### ReturnValue

Ein [ReadOnlySequence](../), das den angeforderten Teilbereich darstellt.

## Siehe auch

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


Erstellt einen Ausschnitt der Sequenz, beginnend bei dem angegebenen Offset.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Start | int64_t | Der Versatz des ersten Elements des Ausschnitts. |

### ReturnValue

Ein [ReadOnlySequence](../), das den angeforderten Teilbereich darstellt.

## Siehe auch

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


Erstellt einen Ausschnitt der Sequenz, definiert durch einen Start und eine Länge.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Start | int64_t | Der Versatz des ersten Elements des Ausschnitts. |
| Länge | int64_t | Die Anzahl der Elemente im Ausschnitt. |

### ReturnValue

Ein [ReadOnlySequence](../), das den angeforderten Teilbereich darstellt.

## Siehe auch

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
