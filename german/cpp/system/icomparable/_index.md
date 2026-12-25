---
title: "System::IComparable‑Klasse"
linktitle: "IComparable"
second_title: "Aspose.Font für C++"
description: "System::IComparable‑Klasse. Definiert eine Methode, die zwei Objekte vergleicht. Objekte dieser Klasse sollten ausschließlich mit der Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 3600
url: /de/cpp/system/icomparable/
---
## IComparable class


Definiert eine Methode, die zwei Objekte vergleicht. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../smartptr/)-Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen zu übergeben.

```cpp
template<typename T>class IComparable : public virtual System::Object
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Objekte, mit denen das aktuelle Objekt verglichen wird |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [CompareTo](./compareto/)(T) | Vergleicht das aktuelle Objekt mit dem angegebenen Objekt. |

## Siehe auch

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
