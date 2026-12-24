---
title: "System::Security::SecureString Klasse"
linktitle: "SecureString"
second_title: "Aspose.Font für C++"
description: "System::Security::SecureString Klasse. Sichere Zeichenkette, die Text darstellt, der vertraulich bleiben sollte. Diese Klasse verschlüsselt die internen Daten nicht. Objekte dieser Klasse sollten ausschließlich mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 100
url: /de/cpp/system.security/securestring/
---
## SecureString class


Secure string, stellt Text dar, der vertraulich zu behandeln ist. Diese Klasse verschlüsselt die internen Daten nicht. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class SecureString : public System::IDisposable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [AppendChar](./appendchar/)(char16_t) | Fügt ein Zeichen am Ende der Zeichenkette hinzu. |
| [Clear](./clear/)() | Löscht alle Zeichen aus dem aktuellen Secure-String. |
| [Copy](./copy/)() const | Erstellt ein Duplikat dieses Secure-Strings. |
| [Dispose](./dispose/)() override | Gibt alle vom aktuellen Objekt genutzten Ressourcen frei. |
| [get_Length](./get_length/)() const | Ermittelt die Anzahl der Zeichen in diesem Secure-String. |
| [InsertAt](./insertat/)(int32_t, char16_t) | Fügt ein Zeichen an der angegebenen Position ein. |
| [IsReadOnly](./isreadonly/)() const | Ermittelt das Flag, das anzeigt, ob dieses Objekt schreibgeschützt ist. |
| [MakeReadOnly](./makereadonly/)() | Macht diesen Secure-String schreibgeschützt. |
| [operator=](./operator=/)(const SecureString\&) |  |
| [RemoveAt](./removeat/)(int32_t) | Entfernt das Zeichen an der angegebenen Position. |
| [SecureString](./securestring/)() | RTTI-Informationen. |
| [SecureString](./securestring/)(const char16_t *, int32_t) | Konstruktor. |
| [SecureString](./securestring/)(const SecureString\&) |  |
| [SetAt](./setat/)(int32_t, char16_t) | Ersetzt das vorhandene Zeichen an der angegebenen Position. |
| [ToUnsecureString](./tounsecurestring/)() const | Kopiert den Inhalt dieses Secure-Strings in ein unsicheres [String](../../system/string/)-Objekt. Mit Vorsicht verwenden. |
| [~SecureString](./~securestring/)() | Destruktor. |
## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Security](../)
* Library [Aspose.Font for C++](../../)
