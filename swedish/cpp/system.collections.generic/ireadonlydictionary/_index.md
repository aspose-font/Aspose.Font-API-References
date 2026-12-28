---
title: "System::Collections::Generic::IReadOnlyDictionary klass"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font för C++"
description: "System::Collections::Generic::IReadOnlyDictionary klass. Gränssnitt för skrivskyddade dictionary-liknande behållare. Objekt av denna klass bör endast allokeras med System::MakeObject() funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 2900
url: /sv/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


Gränssnitt för skrivskyddade dictionary-liknande behållare. Objekt av denna klass bör endast allokeras med hjälp av [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| Parameter | Beskrivning |
| --- | --- |
| TKey | Nyckeltyp. |
| TValue | Värdetyp. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | RTTI-information. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | Getter-funktion. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | Söker efter värdet och hämtar det om det hittas. |

## Se även

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
