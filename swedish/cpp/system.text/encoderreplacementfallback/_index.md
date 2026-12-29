---
title: "System::Text::EncoderReplacementFallback class"
linktitle: "EncoderReplacementFallback"
second_title: "Aspose.Font för C++"
description: "System::Text::EncoderReplacementFallback class. Tillhandahåller en reservstrategi som ersätter felaktig symbol med en platshållare. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körningsfel och/eller påståendefel. Wrappa alltid denna klass i en System::SmartPtr‑pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 1500
url: /sv/cpp/system.text/encoderreplacementfallback/
---
## EncoderReplacementFallback class


Tillhandahåller en reservstrategi som ersätter felaktig symbol med en platshållare. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/)‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)‑pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
class EncoderReplacementFallback : public System::Text::EncoderFallback
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [CreateFallbackBuffer](./createfallbackbuffer/)() override | Skapar reservbuffer. |
| [EncoderReplacementFallback](./encoderreplacementfallback/)() | Konstruktor som använder standard \"?\"-ersättningssträng. |
| [EncoderReplacementFallback](./encoderreplacementfallback/)(const String\&) | Konstruktor. |
| [get_DefaultString](./get_defaultstring/)() const | Hämtar ersättningssträng. |
| [get_MaxCharCount](./get_maxcharcount/)() const override | Hämtar maximalt antal tecken som instansen kan returnera. |
## Se även

* Class [EncoderFallback](../encoderfallback/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
