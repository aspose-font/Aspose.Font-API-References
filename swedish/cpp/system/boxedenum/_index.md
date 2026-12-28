---
title: "System::BoxedEnum class"
linktitle: "BoxedEnum"
second_title: "Aspose.Font för C++"
description: "System::BoxedEnum class. Representerar ett inkapslat uppräkningsvärde. Objekt av denna klass bör endast allokeras med hjälp av funktionen System::MakeObject(). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Wrappa alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 900
url: /sv/cpp/system/boxedenum/
---
## BoxedEnum class


Representerar ett inkapslat uppräkningsvärde. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Wrappa alltid denna klass i en [System::SmartPtr](../smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
template<typename E,typename UT>class BoxedEnum : public System::BoxedValue<typename std::underlying_type<E>::type>
```


| Parameter | Beskrivning |
| --- | --- |
| E | Typ av uppräkningens värde |
| UT | Den underliggande typen för uppräkning **E** |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [BoxedEnum](./boxedenum/)(E) | Skapar en instans som representerar det angivna uppräkningens värde. |
| [GetUnsignedLongLongValue](./getunsignedlonglongvalue/)() const override | Konverterar värdet av den inneslutna uppräkningens konstant till ett 64-bitars heltalsvärde. |
| [IsBoxedEnum](./isboxedenum/)() override | Bestämmer om det aktuella objektet representerar ett inneslutet värde av enum-typ. |
| [ToString](./tostring/)() const override | Konverterar det inneslutna värdet som representeras av det aktuella objektet till en sträng. |

## Se även

* Class [BoxedValue](../boxedvalue/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
