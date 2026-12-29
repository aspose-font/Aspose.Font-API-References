---
title: "System::Web::Services::Protocols::InvokeCompletedEventArgs class"
linktitle: "InvokeCompletedEventArgs"
second_title: "Aspose.Font för C++"
description: "System::Web::Services::Protocols::InvokeCompletedEventArgs class. En instans av denna klass skickas som argument till delegaten InvokeCompletedEventHandler. Objekt av denna klass bör endast allokeras med funktionen System::MakeObject(). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 200
url: /sv/cpp/system.web.services.protocols/invokecompletedeventargs/
---
## InvokeCompletedEventArgs class


En instans av denna klass skickas som argument till delegaten InvokeCompletedEventHandler. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)-pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
class InvokeCompletedEventArgs : public System::ComponentModel::AsyncCompletedEventArgs
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Results](./get_results/)() | Returnerar en samling av asynkrona operationsresultat. |
| [InvokeCompletedEventArgs](./invokecompletedeventargs/)(Exception, bool, System::SharedPtr\<Object\>, System::ArrayPtr\<System::SharedPtr\<Object\>\>) | Skapar en ny instans. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [Empty](../../system/eventargs/empty/) | En statisk medlem som representerar en \"tom\" [EventArgs](../../system/eventargs/) delad pekare (null-pekare). |
## Se även

* Class [AsyncCompletedEventArgs](../../system.componentmodel/asynccompletedeventargs/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
