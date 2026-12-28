---
title: "System::IComparable class"
linktitle: "IComparable"
second_title: "Aspose.Font för C++"
description: "System::IComparable-klass. Definierar en metod som jämför två objekt. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 3600
url: /sv/cpp/system/icomparable/
---
## IComparable class


Definierar en metod som jämför två objekt. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
template<typename T>class IComparable : public virtual System::Object
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av de objekt som det aktuella objektet jämförs med |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [CompareTo](./compareto/)(T) | Jämför det aktuella objektet med det angivna objektet. |

## Se även

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
