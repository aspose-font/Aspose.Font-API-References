---
title: "System::Security::Cryptography::CspParameters klass"
linktitle: "CspParameters"
second_title: "Aspose.Font för C++"
description: "System::Security::Cryptography::CspParameters klass. Parametrar för Cryptographic Service Provider. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 700
url: /sv/cpp/system.security.cryptography/cspparameters/
---
## CspParameters class


Parametrar för Cryptographic Service Provider. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/)-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class CspParameters : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [CspParameters](./cspparameters/)() | Konstruktor. |
| [CspParameters](./cspparameters/)(int) | Konstruktor. |
| [CspParameters](./cspparameters/)(int, const System::String\&) | Konstruktor. |
| [CspParameters](./cspparameters/)(int, const System::String\&, const System::String\&) | Konstruktor. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| [KeyContainerName](./keycontainername/) | RTTI-information. |
| [KeyNumber](./keynumber/) | Anger om den asymmetriska nyckeln är en signaturnyckel eller en utbytesnyckel. |
| [ProviderName](./providername/) | CSP-namn. |
| [ProviderType](./providertype/) | CSP-typ. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
