---
title: "System::Collections::Generic::DefaultComparer Klasse"
linktitle: "DefaultComparer"
second_title: "Aspose.Font für C++"
description: "System::Collections::Generic::DefaultComparer Klasse. Standard-Vergleichsklasse. Verwendet den Operator < und den Operator == zum Vergleichen von Werten. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 1000
url: /de/cpp/system.collections.generic/defaultcomparer/
---
## DefaultComparer class


Standard-Vergleichsklasse. Verwendet den Operator < und den Operator == zum Vergleichen von Werten. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in den [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
template<class T,typename>class DefaultComparer : public System::Collections::Generic::IComparer<T>
```


| Parameter | Beschreibung |
| --- | --- |
| T | Typ, der verglichen wird. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Compare](./compare/)(typename ThisType::args_type, typename ThisType::args_type) const override | RTTI-Informationen. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [BaseType](./basetype/) | Implementiertes Interface. |
| [ThisType](./thistype/) | Aktueller Typ. |

## Siehe auch

* Class [IComparer](../icomparer/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
