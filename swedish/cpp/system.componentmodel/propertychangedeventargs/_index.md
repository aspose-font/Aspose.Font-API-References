---
title: "System::ComponentModel::PropertyChangedEventArgs class"
linktitle: "PropertyChangedEventArgs"
second_title: "Aspose.Font för C++"
description: "System::ComponentModel::PropertyChangedEventArgs class. Argument för PropertyChanged‑händelsen. Objekt av denna klass bör endast allokeras med System::MakeObject()‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr‑pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 1200
url: /sv/cpp/system.componentmodel/propertychangedeventargs/
---
## PropertyChangedEventArgs class


Argument för PropertyChanged‑händelsen. Objekt av denna klass bör endast allokeras med hjälp av [System::MakeObject()](../../system/makeobject/) funktion. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller assertion‑fel. Omge alltid denna klass med [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class PropertyChangedEventArgs : public System::EventArgs
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [get_PropertyName](./get_propertyname/)() | RTTI-information. |
| [PropertyChangedEventArgs](./propertychangedeventargs/)(const String\&) | Initierar argument för PropertyChanged‑händelsen. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [Empty](../../system/eventargs/empty/) | En statisk medlem som representerar en \"tom\" [EventArgs](../../system/eventargs/) delad pekare (null-pekare). |
## Se även

* Class [EventArgs](../../system/eventargs/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
