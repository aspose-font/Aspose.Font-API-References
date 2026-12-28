---
title: "System::ComponentModel::Component-klass"
linktitle: "Component"
second_title: "Aspose.Font för C++"
description: "System::ComponentModel::Component class. Dummy-klass för att göra översatt kod som använder Component class kompilerbar. Objekt av den här klassen bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en System::SmartPtr-pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 400
url: /sv/cpp/system.componentmodel/component/
---
## Component class


Dummy-klass för att göra översatt kod som använder [Component](./) klass kompilerbar. Objekt av den här klassen bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../../system/smartptr/) pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
class Component : public System::MarshalByRefObject,
                  public System::ComponentModel::IComponent
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Component](./component/)() | RTTI-information. |
| [Dispose](./dispose/)(bool) | Stöd för disposable‑mönster; gör ingenting. |
| [get_DesignMode](./get_designmode/)() | Kontrollerar om komponenten är i designläge. |
## Se även

* Class [MarshalByRefObject](../../system/marshalbyrefobject/)
* Class [IComponent](../icomponent/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
