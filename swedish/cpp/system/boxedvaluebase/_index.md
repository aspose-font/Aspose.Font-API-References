---
title: "System::BoxedValueBase‑klass"
linktitle: "BoxedValueBase"
second_title: "Aspose.Font för C++"
description: "System::BoxedValueBase‑klass. En basklass som definierar ett gränssnitt och implementerar några grundläggande metoder för en avledd klass som representerar ett inlåst värde. Objekt av denna klass bör endast allokeras med System::MakeObject()‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr‑pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 1100
url: /sv/cpp/system/boxedvaluebase/
---
## BoxedValueBase class


En basklass som definierar ett gränssnitt och implementerar några grundläggande metoder för en avledd klass som representerar ett inlåst värde. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../makeobject/)‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../smartptr/)‑pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class BoxedValueBase : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [GetTypeCode](./gettypecode/)() const | Returnerar värdet som representerar typen av det inneslutna värdet som representeras av det aktuella objektet. |
| virtual [GetUnsignedLongLongValue](./getunsignedlonglongvalue/)() const | Konverterar den inlåsta som representeras av det aktuella objektet till ett 64‑bitars heltalsvärde. |
| virtual [IsBoxedEnum](./isboxedenum/)() | Bestämmer om det aktuella objektet representerar ett inlåst värde av enum-typ. |
| static [Parse](./parse/)(const TypeInfo\&, const String\&, bool) | Låser värdet av en uppräkningens konstant för den angivna uppräkningen med det angivna namnet. En parameter anger om skiftläget ska ignoreras när strängen som specificerar konstantens namn tolkas. |
| static [Parse](./parse/)(const TypeInfo\&, const String\&) | Låser värdet av en uppräkningens konstant för den angivna uppräkningen med det angivna namnet. |
| [ToString](./tostring/)(const System::String\&) const | Konverterar ett inlåst objekt till en sträng med hjälp av den angivna formatsträngen. |
| virtual [ToString](./tostring/)() const | Analog till C#‑metoden [Object.ToString()](../object/tostring/). Möjliggör konvertering av anpassade objekt till sträng. |
## Se även

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
