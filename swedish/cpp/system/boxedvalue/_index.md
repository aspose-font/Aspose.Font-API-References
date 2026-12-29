---
title: "System::BoxedValue class"
linktitle: "BoxedValue"
second_title: "Aspose.Font för C++"
description: "System::BoxedValue class. Representerar ett inneslutet värde. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 1000
url: /sv/cpp/system/boxedvalue/
---
## BoxedValue class


Representerar ett inneslutet värde. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
template<class T>class BoxedValue : public System::BoxedValueBase,
                                    public std::conditional_t<BoxedValueDetail::ImplementsInterface_v<T, IComparable<T>>, BoxedValueDetail::Comparable<T, BoxedValue<T>>, BoxedValueDetail::NonComparable>,
                                    public std::conditional_t<std::is_same<T, System::String>::value, BoxedValueDetail::BoxedStringBase, BoxedValueDetail::NonBoxedStringBase>
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typ av det inneslutna värdet som representeras av klassen |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [BoxedValue](./boxedvalue/)(const T\&) | Skapar ett objekt som representerar det angivna inneslutna värdet. |
| [Equals](./equals/)(ptr) override | Bestämmer likheten mellan de inneslutna värdena som representeras av det aktuella och det angivna objektet. |
| [GetHashCode](./gethashcode/)() const override | Returnerar en hashkod för det aktuella objektet. |
| [GetType](./gettype/)() const override | Hämtar det faktiska objektets typ. |
| [GetTypeCode](./gettypecode/)() const override | Returnerar värdet som representerar typen av det inneslutna värdet som representeras av det aktuella objektet. |
| [GetUnsignedLongLongValue](./getunsignedlonglongvalue/)() const override | Returnerar numeriskt värde av det inneslutna objektet om det kan kastas, annars noll. |
| [is](./is/)() const | Bestämmer om typen av det inlåsta värdet som representeras av det aktuella objektet är **V**. |
| [IsBoxedEnum](./isboxedenum/)() override | Bestämmer om det aktuella objektet representerar ett inlåst värde av enum-typ. |
| static [Parse](../boxedvaluebase/parse/)(const TypeInfo\&, const String\&, bool) | Låser värdet av en uppräkningens konstant för den angivna uppräkningen med det angivna namnet. En parameter anger om skiftläget ska ignoreras när strängen som specificerar konstantens namn tolkas. |
| static [Parse](../boxedvaluebase/parse/)(const TypeInfo\&, const String\&) | Låser värdet av en uppräkningens konstant för den angivna uppräkningen med det angivna namnet. |
| [ToString](./tostring/)() const override | Konverterar det inlåsta värdet som representeras av det aktuella objektet till en sträng. |
| [ToString](../boxedvaluebase/tostring/)(const System::String\&) const | Konverterar ett inlåst objekt till en sträng med hjälp av den angivna formatsträngen. |
| [unbox](./unbox/)() const | Packar upp värdet som representeras av det aktuella objektet. |

## Se även

* Class [BoxedValueBase](../boxedvaluebase/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
