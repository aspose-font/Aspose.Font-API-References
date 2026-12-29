---
title: "System::Data::Common::DbProviderFactory-klass"
linktitle: "DbProviderFactory"
second_title: "Aspose.Font för C++"
description: "System::Data::Common::DbProviderFactory-klass. Leverantör för åtkomst till databas. Objekt av denna klass bör endast allokeras med funktionen System::MakeObject(). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller assertionfel. Omslut alltid denna klass i en System::SmartPtr pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 600
url: /sv/cpp/system.data.common/dbproviderfactory/
---
## DbProviderFactory class


Leverantör för åtkomst till databas. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller assertionfel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class DbProviderFactory : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [CreateCommand](./createcommand/)() | RTTI-information. |
| virtual [CreateConnection](./createconnection/)() | Skapar databasanslutning. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Data::Common](../)
* Library [Aspose.Font for C++](../../)
