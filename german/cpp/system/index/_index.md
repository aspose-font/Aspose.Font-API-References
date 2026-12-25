---
title: "System::Index Klasse"
linktitle: "Index"
second_title: "Aspose.Font für C++"
description: "System::Index Klasse. Stellt einen Index in einer Sammlung dar. Der Index kann vom Anfang oder vom Ende aus sein. Dieser Typ sollte auf dem Stack zugewiesen und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die System::SmartPtr Klasse, um Objekte dieses Typs in C++ zu verwalten."
type: docs
weight: 4300
url: /de/cpp/system/index/
---
## Index class


Stellt einen Index in einer Sammlung dar. Der Index kann vom Anfang oder vom Ende aus sein. Dieser Typ sollte auf dem Stack zugewiesen und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die [System::SmartPtr](../smartptr/) Klasse, um Objekte dieses Typs zu verwalten.

```cpp
class Index : public System::Details::BoxableObjectBase
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Equals](./equals/)(const Index\&) const | Bestimmt, ob die aktuelle Instanz und das angegebene [Index](./) dieselbe Position darstellen. |
| static [FromEnd](./fromend/)(int32_t) | Erstellt ein [Index](./), das relativ zum Ende der Sammlung ist. |
| static [get_End](./get_end/)() | Gibt ein [Index](./)-Objekt zurück, das das Ende einer Sammlung darstellt. |
| [get_IsFromEnd](./get_isfromend/)() const | Gibt einen Wert zurück, der angibt, ob der Index vom Ende aus ist. |
| static [get_Start](./get_start/)() | Gibt ein [Index](./)-Objekt zurück, das den Anfang einer Sammlung darstellt. |
| [get_Value](./get_value/)() const | Gibt den Indexwert zurück. |
| [GetHashCode](./gethashcode/)() const | Gibt einen Hashcode für den aktuellen Index zurück. |
| [GetOffset](./getoffset/)(int32_t) const | Konvertiert das aktuelle [Index](./) in einen Offset vom Anfang einer Sammlung mit der angegebenen Länge. |
| [Index](./index/)() | Konstruiert eine Instanz, die den Anfang einer Sammlung darstellt. |
| [Index](./index/)(int32_t) | Konstruiert eine Instanz, die die angegebene Position vom Anfang einer Sammlung darstellt. |
| [Index](./index/)(int32_t, bool) | Konstruiert eine Instanz, die den angegebenen Index darstellt. |
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
