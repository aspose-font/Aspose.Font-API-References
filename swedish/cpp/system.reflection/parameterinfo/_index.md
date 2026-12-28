---
title: "System::Reflection::ParameterInfo class"
linktitle: "ParameterInfo"
second_title: "Aspose.Font för C++"
description: "System::Reflection::ParameterInfo class. Upptäcker attributen för en parameter och ger åtkomst till parametermetadata. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Packa alltid in denna klass i en System::SmartPtr‑pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 1000
url: /sv/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Upptäcker attributen för en parameter och ger åtkomst till parametermetadata. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/)‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Packa alltid in denna klass i en [System::SmartPtr](../../system/smartptr/)‑pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class ParameterInfo : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Hämtar standardvärdet för parametern. |
| [get_IsIn](./get_isin/)() const | Hämtar ett värde som indikerar om detta är en inparameter. |
| [get_IsOptional](./get_isoptional/)() const | Hämtar ett värde som indikerar om denna parameter är valfri. |
| [get_IsOut](./get_isout/)() const | Hämtar ett värde som indikerar om detta är en utparameter. |
| [get_IsRetval](./get_isretval/)() const | Hämtar ett värde som indikerar om detta är en Retval‑parameter. |
| [get_Name](./get_name/)() const | Hämtar namnet på parametern. |
| [get_ParameterType](./get_parametertype/)() const | Hämtar typen för denna parameter. |
| [get_Position](./get_position/)() const | Hämtar den nollbaserade positionen för parametern i den formella parameterlistan. |
| [ParameterInfo](./parameterinfo/)() | Initierar en ny instans av klassen [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | Initierar en ny instans av klassen [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | Sätter namnet på parametern. |
| [SetOptional](./setoptional/)(bool) | Sätter den valfria flaggan. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Sätter typen för parametern. |
| [SetPosition](./setposition/)(int) | Sätter positionen för parametern i parameterlistan. |
| [ToString](./tostring/)() const override | Returnerar en sträng som representerar den aktuella [ParameterInfo](./). |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
