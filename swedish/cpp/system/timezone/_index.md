---
title: "System::TimeZone-klass"
linktitle: "TimeZone"
second_title: "Aspose.Font för C++"
description: "System::TimeZone-klass. Representerar en tidszon. Objekt av denna klass bör endast allokeras med funktionen System::MakeObject(). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr‑pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 7100
url: /sv/cpp/system/timezone/
---
## TimeZone class


Representerar en tidszon. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class TimeZone : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [get_CurrentTimeZone](./get_currenttimezone/)() | Returnerar en ny instans av klassen [TimeZone](./) som representerar den aktuella tidszonen. |
| virtual [get_DaylightName](./get_daylightname/)() const | Returnerar ett namn för sommartiden för tidszonen som det aktuella objektet representerar. |
| virtual [get_StandardName](./get_standardname/)() const | Returnerar ett namn för standardtiden för tidszonen som det aktuella objektet representerar. |
| virtual [GetDaylightChanges](./getdaylightchanges/)(int32_t) | Returnerar sommartidsperioden för ett specifikt år. |
| virtual [GetUtcOffset](./getutcoffset/)(DateTime) | Returnerar UTC‑förskjutningen för den angivna lokala tiden. |
| virtual [IsDaylightSavingTime](./isdaylightsavingtime/)(DateTime) | Bestämmer om datum- och tidsvärdet som representeras av det angivna [DateTime](../datetime/)-objektet faller inom sommartidsintervallet för tidszonen som det aktuella [TimeZone](./)-objektet representerar. |
## Se även

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
