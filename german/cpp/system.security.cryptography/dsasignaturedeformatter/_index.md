---
title: "System::Security::Cryptography::DSASignatureDeformatter Klasse"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font für C++"
description: "System::Security::Cryptography::DSASignatureDeformatter Klasse. Wird zum Verifizieren von DSA-Signaturen verwendet. Objekte dieser Klasse sollten nur über die System::MakeObject()-Funktion alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben in C++."
type: docs
weight: 1100
url: /de/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


Wird zum Verifizieren der [DSA](../dsa/) Signaturen verwendet. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Pointer ein und verwenden Sie diesen Pointer, um ihn als Argument an Funktionen zu übergeben.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | Konstruktor. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Konstruktor. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Legt den zu verwendenden Hash-Algorithmus fest. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Legt den Schlüssel fest, der für die Verifizierung verwendet wird. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | Verifiziert die [DSA](../dsa/) Signatur des angegebenen Hashwertes. |
## Siehe auch

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
