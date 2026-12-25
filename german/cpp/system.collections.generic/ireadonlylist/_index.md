---
title: "System::Collections::Generic::IReadOnlyList Klasse"
linktitle: "IReadOnlyList"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::IReadOnlyList Klasse. Schnittstelle eines schreibgeschützten, indizierten Containers von Elementen. Objekte dieser Klasse sollten nur mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 3000
url: /de/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


Schnittstelle eines schreibgeschützten, indizierten Containers von Elementen. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| Parameter | Beschreibung |
| --- | --- |
| T | Elementtyp. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | Liefert das Element am angegebenen Index. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [BaseType](./basetype/) | RTTI-Informationen. |
| [ThisType](./thistype/) | Dieser Typ. |
| [ValueType](./valuetype/) | Werttyp. |

## Siehe auch

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
