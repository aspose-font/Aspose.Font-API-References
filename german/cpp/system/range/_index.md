---
title: "System::Range Klasse"
linktitle: "Range"
second_title: "Aspose.Font für C++"
description: "System::Range Klasse. Stellt einen Bereich mit einem Start‑ und End‑Index dar. Dieser Typ sollte auf dem Stack zugewiesen und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die System::SmartPtr Klasse, um Objekte dieses Typs in C++ zu verwalten."
type: docs
weight: 5900
url: /de/cpp/system/range/
---
## Range class


Stellt einen Bereich mit einem Start‑ und End‑Index dar. Dieser Typ sollte auf dem Stack zugewiesen und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die [System::SmartPtr](../smartptr/) Klasse, um Objekte dieses Typs zu verwalten.

```cpp
class Range : public System::Details::BoxableObjectBase
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | Erstellt einen Bereich, der am Anfang der Sammlung beginnt und beim angegebenen End‑Index endet. |
| [Equals](./equals/)(const Range\&) const | Bestimmt, ob der aktuelle Bereich dem angegebenen Bereich entspricht. |
| static [get_All](./get_all/)() | Gibt einen [Range](./) zurück, der die gesamte Sammlung darstellt. |
| [get_End](./get_end/)() const | Liefert den End‑Index. |
| [get_Start](./get_start/)() const | Liefert den Start‑Index. |
| [GetHashCode](./gethashcode/)() const | Gibt einen Hash‑Code für den aktuellen Bereich zurück. |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | Berechnet den nullbasierten Start‑Offset und die Länge für die angegebene Sammlungsgröße. |
| [Range](./range/)() | Erstellt einen leeren Bereich. |
| [Range](./range/)(const Index\&, const Index\&) | Erstellt einen [Range](./) aus den angegebenen Start‑ und End‑Indizes. |
| static [StartAt](./startat/)(const Index\&) | Erstellt einen Bereich, der beim angegebenen Start‑Index beginnt und bis zum Ende der Sammlung reicht. |
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
