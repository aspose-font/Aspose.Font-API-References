---
title: "System::Web::Services::Protocols::SoapClientMessage class"
linktitle: "SoapClientMessage"
second_title: "Aspose.Font för C++"
description: "System::Web::Services::Protocols::SoapClientMessage class. Representerar data i en SOAP-förfrågan som skickas eller ett SOAP-svar som tas emot. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Wrappa alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 300
url: /sv/cpp/system.web.services.protocols/soapclientmessage/
---
## SoapClientMessage class


Representerar data i en SOAP-förfrågan som skickas eller ett SOAP-svar som tas emot. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operator new, eftersom det kan leda till körfel och/eller påståendefel. Wrappa alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class SoapClientMessage : public System::Web::Services::Protocols::SoapMessage
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Action](./get_action/)() override | Returnerar ett värde för attributet 'SOAPAction'. |
| [get_Client](./get_client/)() | Returnerar en instans av klientens proxy-klass. |
| virtual [get_OneWay](./get_oneway/)() | Returnerar ett värde som visar om en klient inte väntar på att servern ska slutföra bearbetningen av en metod. |
| [get_SoapVersion](./get_soapversion/)() override | Returnerar den SOAP‑version som används. |
| [get_Url](./get_url/)() override | Returnerar XML [Web](../../system.web/) tjänstens URL. |
| [SoapClientMessage](./soapclientmessage/)(System::SharedPtr\<SoapHttpClientProtocol\>, System::SharedPtr\<SoapMethodStubInfo\>, String, System::ArrayPtr\<System::SharedPtr\<Object\>\>) | Skapar en ny instans. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| [MethodStubInfo](./methodstubinfo/) | RTTI-information. |
| [Parameters](./parameters/) | En samling parametrar. |
## Se även

* Class [SoapMessage](../soapmessage/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
