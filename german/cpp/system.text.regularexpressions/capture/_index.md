---
title: "System::Text::RegularExpressions::Capture class"
linktitle: "Capture"
second_title: "Aspose.Font für C++"
description: "System::Text::RegularExpressions::Capture-Klasse. Ergebnis eines einzelnen Subausdrucks-Matchings. Objekte dieser Klasse sollten nur über die System::MakeObject()-Funktion alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 100
url: /de/cpp/system.text.regularexpressions/capture/
---
## Capture class


Ergebnis eines einzelnen Subausdrucks-Matchings. Objekte dieser Klasse sollten nur über die [System::MakeObject()](../../system/makeobject/)-Funktion alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/)-Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen zu übergeben.

```cpp
class Capture : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Capture](./capture/)(const UStringPtr\&, int, int) | Konstruktor. |
| [get_Index](./get_index/)() const | Ermittelt den Index des erfassten Teilstrings. |
| [get_Length](./get_length/)() const | Ermittelt die Länge des erfassten Teilstrings. |
| [get_Value](./get_value/)() const | Ermittelt den erfassten Teilstring. |
| [ToString](./tostring/)() const override | Ermittelt den erfassten Teilstring. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Text::RegularExpressions](../)
* Library [Aspose.Font for C++](../../)
