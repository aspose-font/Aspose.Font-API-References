---
title: "System::Net::DnsEndPoint klass"
linktitle: "DnsEndPoint"
second_title: "Aspose.Font för C++"
description: "System::Net::DnsEndPoint-klass. Innehåller information som används av applikationen för att ansluta till tjänsten. Objekt av denna klass bör endast allokeras med System::MakeObject() funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 900
url: /sv/cpp/system.net/dnsendpoint/
---
## DnsEndPoint class


Innehåller information som används av applikationen för att ansluta till tjänsten. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller assertionsfel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class DnsEndPoint : public System::Net::EndPoint
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DnsEndPoint](./dnsendpoint/)(String, int32_t) | Skapar en ny instans. |
| [DnsEndPoint](./dnsendpoint/)(String, int32_t, System::Net::Sockets::AddressFamily) | Skapar en ny instans. |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override | Jämför objekt med C# [Object.Equals](../../system/object/equals/) semantik. |
| [get_AddressFamily](./get_addressfamily/)() override | RTTI-information. |
| [get_Host](./get_host/)() | RTTI-information. |
| [get_Port](./get_port/)() | Returnerar portnumret. |
| [GetHashCode](./gethashcode/)() const override | Analog till C#-metoden [Object.GetHashCode()](../../system/object/gethashcode/). Möjliggör hashning av anpassade objekt. |
| [ToString](./tostring/)() const override | Analog till C# [Object.ToString()](../../system/object/tostring/) metod. Möjliggör konvertering av anpassade objekt till sträng. |
## Se även

* Class [EndPoint](../endpoint/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
