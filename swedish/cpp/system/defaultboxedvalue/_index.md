---
title: "System::DefaultBoxedValue-klass"
linktitle: "DefaultBoxedValue"
second_title: "Aspose.Font för C++"
description: "System::DefaultBoxedValue-klass. Implementering av BoxedValue-klassen. Tillåter att BoxingValue-specialiseringar deklareras utan att duplicera gemensam kod. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller assertionsfel. Wrappa alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 2200
url: /sv/cpp/system/defaultboxedvalue/
---
## DefaultBoxedValue class


[BoxedValue](../boxedvalue/) class implementation. Allows it BoxingValue specializations to be declared without duplicating common code. Objects of this class should only be allocated using [System::MakeObject()](../makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
template<class T>class DefaultBoxedValue : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DefaultBoxedValue](./defaultboxedvalue/)(const T\&) | Konstruerar en ny instans av [DefaultBoxedValue](./)-klassen som representerar det angivna värdet. |
| [Equals](./equals/)(ptr) override | Bestämmer likheten mellan de inneslutna värdena som representeras av det aktuella och det angivna objektet. |
| [GetHashCode](./gethashcode/)() const override | Returnerar en hashkod för det aktuella objektet. |
| [GetType](./gettype/)() const override | Hämtar det faktiska objektets typ. |
| [is](./is/)() const | Bestämmer om typen av det inlåsta värdet som representeras av det aktuella objektet är **V**. |
| [ToString](./tostring/)() const override | Returnerar strängrepresentationen av det boxed värdet. |
| [unbox](./unbox/)() const | Avboxar det boxed värdet. |
## Se även

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
