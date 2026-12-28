---
title: "System::Net::CookieParser klass"
linktitle: "CookieParser"
second_title: "Aspose.Font för C++"
description: "System::Net::CookieParser klass. Används för att tolka en cookie‑header och skapa en instans av Cookie‑klassen. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr‑pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 600
url: /sv/cpp/system.net/cookieparser/
---
## CookieParser class


Används för att tolka en cookie‑header och skapa en instans av klassen [Cookie](../cookie/). Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i pekaren [System::SmartPtr](../../system/smartptr/) och använd pekaren för att skicka den till funktioner som argument.

```cpp
class CookieParser : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [CheckQuoted](./checkquoted/)(String) | Kontrollerar om den angivna strängen är omgiven av citattecken. |
| [CookieParser](./cookieparser/)(String) | RTTI-information. |
| [Get](./get/)() | Returnerar en instans baserad på den angivna strängen. |
| [GetServer](./getserver/)() | Hämtar server‑cookien. |
| [GetString](./getstring/)() | Returnerar strängrepresentationen av en cookie‑header. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
