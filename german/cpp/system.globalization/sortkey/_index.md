---
title: "System::Globalization::SortKey class"
linktitle: "SortKey"
second_title: "Aspose.Font für C++"
description: "System::Globalization::SortKey Klasse. Abbildung einer Zeichenkette auf ihren Sortierschlüssel. Objekte dieser Klasse sollten nur mit der System::MakeObject()-Funktion alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 2200
url: /de/cpp/system.globalization/sortkey/
---
## SortKey class


Abbildung einer Zeichenkette auf ihren Sortierschlüssel. Objekte dieser Klasse sollten nur mit der [System::MakeObject()](../../system/makeobject/) Funktion alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class SortKey : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [Compare](./compare/)(const SortKeyPtr\&, const SortKeyPtr\&) | Vergleicht zwei Sortierschlüssel. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | Prüft, ob das angegebene Objekt dem aktuellen [SortKey](./) Objekt entspricht. |
| virtual [get_KeyData](./get_keydata/)() | Liefert das Byte-Array, das das aktuelle Objekt darstellt. |
| virtual [get_OriginalString](./get_originalstring/)() | Liefert die ursprüngliche Zeichenkette, die zur Erstellung dieses Objekts verwendet wurde. |
| [GetHashCode](./gethashcode/)() const override | Ermittelt den Hashcode für das aktuelle [SortKey](./)-Objekt. |
| [operator=](./operator=/)(const SortKey\&) |  |
| [SortKey](./sortkey/)(const SortKey\&) |  |
| [ToString](./tostring/)() const override | Konvertiert das aktuelle Objekt in seine Zeichenkettenrepräsentation. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
