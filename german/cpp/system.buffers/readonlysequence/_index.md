---
title: "System::Buffers::ReadOnlySequence Klasse"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ReadOnlySequence Klasse. Stellt eine Sequenz von Elementen dar, die entweder durch einen einzelnen zusammenhängenden Speicherblock oder durch eine verkettete Liste zusammenhängender Speichersegmente in C++ unterstützt wird."
type: docs
weight: 700
url: /de/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Stellt eine Sequenz von Elementen dar, die entweder durch einen einzelnen zusammenhängenden Speicherblock oder durch eine verkettete Liste zusammenhängender Speichersegmente unterstützt werden kann.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Elemente in der Sequenz. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Bestimmt, ob die aktuelle Sequenz denselben Bereich wie die angegebene Sequenz referenziert. |
| static [get_Empty](./get_empty/)() | Liefert die Standard-(leere) [ReadOnlySequence](./)-Instanz. |
| [get_End](./get_end/)() const | Liefert die Position unmittelbar nach dem letzten Element in der Sequenz. |
| [get_First](./get_first/)() const | Liefert den ersten Speicherblock der Sequenz. |
| [get_FirstSpan](./get_firstspan/)() const | Liefert den ersten Speicherblock der Sequenz als schreibgeschützten Span. |
| [get_IsEmpty](./get_isempty/)() const | Bestimmt, ob die Sequenz leer ist. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Bestimmt, ob die Sequenz aus einem einzigen zusammenhängenden Speicherblock besteht. |
| [get_Length](./get_length/)() const | Liefert die Anzahl der Elemente in der Sequenz. |
| [get_Start](./get_start/)() const | Liefert die Position des ersten Elements in der Sequenz. |
| [GetHashCode](./gethashcode/)() const | Gibt einen Hashcode für die aktuelle Sequenz zurück. |
| [GetPosition](./getposition/)(int64_t) const | Liefert die Position am angegebenen nullbasierten Offset vom Beginn der Sequenz. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Liefert die Position am angegebenen nullbasierten Offset von der angegebenen Ausgangsposition. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Bestimmt, ob die aktuelle Sequenz einen anderen Bereich als die angegebene Sequenz referenziert. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Bestimmt, ob die aktuelle Sequenz denselben Bereich wie die angegebene Sequenz referenziert. |
| [ReadOnlySequence](./readonlysequence/)() | Erstellt eine leere [ReadOnlySequence](./). |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Konstruiert eine einsegmentige Sequenz, die den angegebenen zusammenhängenden Speicher umschließt. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Konstruiert eine mehrsegmentige Sequenz aus einem Bereich, der durch eine Start‑ und Endposition definiert ist. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Konstruiert eine mehrsegmentige Sequenz aus einer verketteten Liste von Segmenten. |
| [Slice](./slice/)(int64_t) const | Erstellt einen Ausschnitt der Sequenz, beginnend bei dem angegebenen Offset. |
| [Slice](./slice/)(int64_t, int64_t) const | Erstellt einen Ausschnitt der Sequenz, definiert durch einen Start und eine Länge. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Erstellt einen Ausschnitt der Sequenz, definiert durch einen Start und eine Endposition. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Ruft den Speicherblock ab, der die angegebene Position enthält. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| static [Empty](./empty/) | Die Standard- (leere) [ReadOnlySequence](./)-Instanz. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [value_type](./value_type/) | Der Elementtyp. |

## Siehe auch

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
