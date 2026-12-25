---
title: "System::Collections::Generic::IList‑Klasse"
linktitle: "IList"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::IList‑Klasse. Schnittstelle eines indizierten Containers von Elementen. Objekte dieser Klasse sollten ausschließlich mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 2700
url: /de/cpp/system.collections.generic/ilist/
---
## IList class


Schnittstelle eines indizierten Containers von Elementen. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/)‑Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen zu übergeben.

```cpp
template<typename T>class IList : public System::Collections::Generic::ICollection<T>
```


| Parameter | Beschreibung |
| --- | --- |
| T | Elementtyp. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [_add_range](./_add_range/)(std::initializer_list\<T\>) | Fügt der Sammlung einen Bereich von Elementen hinzu. |
| [get_IsFixedSize](./get_isfixedsize/)() | Prüft, ob die Sammlung eine feste Größe hat. |
| virtual [idx_get](./idx_get/)(int) const | Liefert das Element am angegebenen Index. |
| virtual [idx_set](./idx_set/)(int, T) | Setzt das Element am angegebenen Index. |
| virtual [IndexOf](./indexof/)(const T\&) const | Ermittelt den Index des ersten Auftretens des Elements im Container. |
| virtual [Insert](./insert/)(int, const T\&) | Fügt ein Element an der angegebenen Position ein und verschiebt andere Elemente. |
| virtual [RemoveAt](./removeat/)(int) | Entfernt das Element an dem angegebenen Index. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [BaseType](./basetype/) | RTTI-Informationen. |
| [ThisType](./thistype/) | Dieser Typ. |
| [ValueType](./valuetype/) | Werttyp. |

## Siehe auch

* Class [ICollection](../icollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
