---
title: "System::SequencePosition Klasse"
linktitle: "SequencePosition"
second_title: "Aspose.Font für C++"
description: "System::SequencePosition Klasse. Stellt die Position eines Elements in einer Sequenz dar. Sie kapselt eine Referenz auf ein Segmentobjekt (gewöhnlich gehalten von einem ReadOnlySequence) und einen ganzzahligen Offset in diesem Segment. Dieser Typ sollte auf dem Stack alloziert und Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die Klasse System::SmartPtr, um Objekte dieses Typs in C++ zu verwalten."
type: docs
weight: 6300
url: /de/cpp/system/sequenceposition/
---
## SequencePosition class


Stellt die Position eines Elements in einer Sequenz dar. Sie kapselt eine Referenz auf ein Segmentobjekt (gewöhnlich gehalten von einem ReadOnlySequence) und einen ganzzahligen Offset in diesem Segment. Dieser Typ sollte auf dem Stack alloziert und Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die Klasse [System::SmartPtr](../smartptr/) zur Verwaltung von Objekten dieses Typs.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Bestimmt, ob die aktuelle [SequencePosition](./) und die angegebene dieselbe Position darstellen. |
| [GetHashCode](./gethashcode/)() const | Gibt einen Hashcode für die aktuelle [SequencePosition](./) zurück. |
| [GetInteger](./getinteger/)() const | Ermittelt den ganzzahligen Offset, der zum referenzierten Segment gehört. |
| [GetObject](./getobject/)() const | Ermittelt die Segmentreferenz, in die diese Position zeigt. |
| [SequencePosition](./sequenceposition/)() | Konstruiert eine Standard-[SequencePosition](./), die auf kein Segment verweist. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Konstruiert eine [SequencePosition](./), die die angegebene Segmentreferenz identifiziert. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Konstruiert eine [SequencePosition](./), die die angegebene Segmentreferenz und einen ganzzahligen Offset innerhalb dieses Segments identifiziert. |
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
