---
title: "Klasse System::ICustomFormatter"
linktitle: "ICustomFormatter"
second_title: "Aspose.Font für C++"
description: "Klasse System::ICustomFormatter. Definiert eine Methode, die eine benutzerdefinierte Formatierung einer Zeichenkettenrepräsentation eines durch das angegebene Objekt dargestellten Werts durchführt. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 3800
url: /de/cpp/system/icustomformatter/
---
## ICustomFormatter class


Definiert eine Methode, die eine benutzerdefinierte Formatierung einer Zeichenkettenrepräsentation eines durch das angegebene Objekt dargestellten Werts durchführt. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../smartptr/)‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class ICustomFormatter : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [Format](./format/)(System::String, System::SharedPtr\<System::Object\>, System::SharedPtr\<System::IFormatProvider\>) | Gibt eine Zeichenkettenrepräsentation eines durch das aktuelle Objekt dargestellten Werts zurück, wobei das angegebene Format verwendet wird. |
## Siehe auch

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
