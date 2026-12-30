---
title: "System::Security::Cryptography::DSASignatureFormatter Klasse"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::DSASignatureFormatter Klasse. Wird verwendet, um eine DSA-Signatur zu erstellen. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 1200
url: /de/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


Verwendet, um eine [DSA](../dsa/) Signatur zu erstellen. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | Erstellt die [DSA](../dsa/) Signatur für den angegebenen Hash. |
| [DSASignatureFormatter](./dsasignatureformatter/)() | Konstruktor. |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Konstruktor. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Legt den zu verwendenden Hash-Algorithmus fest. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Legt den Schlüssel fest, der zum Signieren verwendet wird. |
## Siehe auch

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
