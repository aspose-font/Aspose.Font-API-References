---
title: "System::Collections::Generic::IReadOnlyCollection Klasse"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::IReadOnlyCollection Klasse. Schnittstelle einer schreibgeschützten Sammlung von Elementen. Objekte dieser Klasse sollten nur mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Verpacken Sie diese Klasse immer in einen System::SmartPtr-Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 2800
url: /de/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


Schnittstelle einer schreibgeschützten Sammlung von Elementen. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [get_Count](./get_count/)() const | Liefert die Anzahl der Elemente in der Sammlung. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [ThisType](./thistype/) | Name des Sammlungstyps. |
| [ValueType](./valuetype/) | RTTI-Informationen. |

## Siehe auch

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
