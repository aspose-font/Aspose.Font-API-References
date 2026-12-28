---
title: "System::Security::Cryptography::DSASignatureFormatter klass"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::DSASignatureFormatter klass. Används för att skapa en DSA-signatur. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 1200
url: /sv/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


Används för att skapa en [DSA](../dsa/) signatur. Objekt av denna klass bör endast allokeras med hjälp av [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att resultera i körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | Skapar [DSA](../dsa/) signaturen för den angivna hashen. |
| [DSASignatureFormatter](./dsasignatureformatter/)() | Konstruktor. |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Konstruktor. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Ställer in hash-algoritmen som ska användas. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Ställer in nyckeln som ska användas för signering. |
## Se även

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
