---
title: "System::Collections::Generic::IReadOnlyList-klass"
linktitle: "IReadOnlyList"
second_title: "Aspose.Font för C++"
description: "System::Collections::Generic::IReadOnlyList-klass. Gränssnitt för en skrivskyddad indexerad behållare av element. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 3000
url: /sv/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


Gränssnitt för en skrivskyddad indexerad behållare av element. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| Parameter | Beskrivning |
| --- | --- |
| T | Elementtyp. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | Hämtar element på angivet index. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [BaseType](./basetype/) | RTTI-information. |
| [ThisType](./thistype/) | Denna typ. |
| [ValueType](./valuetype/) | Värdetyp. |

## Se även

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
