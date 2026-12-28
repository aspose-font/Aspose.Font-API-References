---
title: "System::Diagnostics::TraceListenerCollection klass"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font för C++"
description: "System::Diagnostics::TraceListenerCollection klass. Tillhandahåller en lista med TraceListener-objekt. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 900
url: /sv/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Tillhandahåller en lista med [TraceListener](../tracelistener/)-objekt. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/)-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)-pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Lägger till lyssnare i slutet av listan. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Lägger till en array av lyssnare i slutet av listan. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Lägger till innehållet från en annan lyssnarsamling i slutet av listan. |
| [AddRange](./addrange/)(IEnumerablePtr) | RTTI-data. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Sätter lyssnare på angiven position. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Infogar lyssnare på angiven position. |
| [TraceListenerCollection](./tracelistenercollection/)() | Skapar en tom samling. |
## Se även

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
