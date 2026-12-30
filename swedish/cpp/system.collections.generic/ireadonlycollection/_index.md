---
title: "System::Collections::Generic::IReadOnlyCollection-klass"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font för C++"
description: "System::Collections::Generic::IReadOnlyCollection-klass. Gränssnitt för en skrivskyddad samling av element. Objekt av denna klass bör endast allokeras med System::MakeObject() funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 2800
url: /sv/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


Gränssnitt för en skrivskyddad samling av element. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i [System::SmartPtr](../../system/smartptr/) pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [get_Count](./get_count/)() const | Hämtar antalet element i samlingen. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [ThisType](./thistype/) | Namn på samlingstyp. |
| [ValueType](./valuetype/) | RTTI-information. |

## Se även

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
