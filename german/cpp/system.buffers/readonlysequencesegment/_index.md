---
title: "System::Buffers::ReadOnlySequenceSegment Klasse"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ReadOnlySequenceSegment Klasse. Stellt einen verketteten Listenknoten dar, der ein einzelnes zusammenhängendes Speichersegment enthält, das an einer mehrsegmentigen ReadOnlySequence<T> in C++ teilnimmt."
type: docs
weight: 800
url: /de/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Stellt einen verketteten Listenknoten dar, der ein einzelnes zusammenhängendes Speichersegment enthält, das an einer mehrsegmentigen [ReadOnlySequence<T>](../readonlysequence/) teilnimmt.

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der vom Segment gehaltenen Elemente. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Memory](./get_memory/)() const | Liefert den zusammenhängenden Speicher, der von diesem Segment gehalten wird. |
| [get_Next](./get_next/)() const | Liefert das nächste Segment in der Sequenz. |
| [get_RunningIndex](./get_runningindex/)() const | Liefert den Index des ersten Elements dieses Segments innerhalb der gesamten Sequenz. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Konstruiert ein leeres Segment. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Konstruiert ein Segment, das den angegebenen Speicherblock umschließt. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Setzt den zusammenhängenden Speicher, der von diesem Segment gehalten wird. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Setzt das nächste Segment in der Sequenz. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Setzt den Index des ersten Elements dieses Segments innerhalb der gesamten Sequenz. |

## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
