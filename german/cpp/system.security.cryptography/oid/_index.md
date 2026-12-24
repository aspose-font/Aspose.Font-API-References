---
title: "System::Security::Cryptography::Oid Klasse"
linktitle: "Oid"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::Oid Klasse. Kryptografischer Objektbezeichner. Objekte dieser Klasse sollten nur über die System::MakeObject() Funktion alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben in C++."
type: docs
weight: 2500
url: /de/cpp/system.security.cryptography/oid/
---
## Oid class


Kryptografischer Objektbezeichner. Objekte dieser Klasse sollten nur über die [System::MakeObject()](../../system/makeobject/) Funktion alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in den [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class Oid : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [FromFriendlyName](./fromfriendlyname/)(const String\&, OidGroup) | Erstellt OID-Objekt aus dem angegebenen OID-freundlichen Namen. |
| static [FromOidValue](./fromoidvalue/)(const String\&, OidGroup) | Erstellt OID-Objekt aus dem angegebenen OID-Wert. |
| [get_FriendlyName](./get_friendlyname/)() const | Liefert benutzerfreundlichen Namen des Objekts. |
| [get_Value](./get_value/)() const | Liefert Objektbezeichnerzeichenfolge. |
| [Oid](./oid/)() | RTTI-Informationen. |
| [Oid](./oid/)(const SharedPtr\<Oid\>\&) | Kopierkonstruktor. |
| [Oid](./oid/)(const String\&) | Konstruktor. |
| [Oid](./oid/)(const String\&, const String\&) | Konstruktor. |
| [set_FriendlyName](./set_friendlyname/)(const String\&) | Setzt benutzerfreundlichen Namen des Objekts. |
| [set_Value](./set_value/)(const String\&) | Setzt Objektbezeichnerzeichenfolge. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
