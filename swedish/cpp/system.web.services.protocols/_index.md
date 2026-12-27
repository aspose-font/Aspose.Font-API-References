---
title: "Namnutrymmet System::Web::Services::Protocols"
linktitle: "System::Web::Services::Protocols"
second_title: "Aspose.Font för C++"
description: "Hur man använder namnutrymmet System::Web::Services::Protocols i C++."
type: docs
weight: 8700
url: /sv/cpp/system.web.services.protocols/
---



## Klasser

| Klass | Beskrivning |
| --- | --- |
| [HttpWebClientProtocol](./httpwebclientprotocol/) | Denna basklass används i alla XML‑[Web](../system.web/)‑tjänsteklientproxier som använder HTTP. Objekt av den här klassen bör endast allokeras med hjälp av [System::MakeObject()](../system/makeobject/)‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../system/smartptr/)‑pekare och använd pekaren för att skicka den till funktioner som argument. |
| [InvokeCompletedEventArgs](./invokecompletedeventargs/) | En instans av den här klassen skickas som argument till InvokeCompletedEventHandler-delegaten. Objekt av den här klassen bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../system/smartptr/)-pekare och använd den pekaren för att skicka den till funktioner som argument. |
| [SoapClientMessage](./soapclientmessage/) | Representerar data i en SOAP-förfrågan som skickas eller ett SOAP-svar som tas emot. Objekt av den här klassen bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../system/smartptr/)-pekare och använd den pekaren för att skicka den till funktioner som argument. |
| [SoapDocumentMethodAttribute](./soapdocumentmethodattribute/) | Anger att alla SOAP-meddelanden som skickas eller returneras från metoden använder dokumentformatet. Objekt av den här klassen bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../system/smartptr/)-pekare och använd den pekaren för att skicka den till funktioner som argument. |
| [SoapDocumentServiceAttribute](./soapdocumentserviceattribute/) | Ställer in standardformatet för SOAP-förfrågningar och -svar. Objekt av den här klassen bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../system/smartptr/)-pekare och använd den pekaren för att skicka den till funktioner som argument. |
| [SoapHeader](./soapheader/) | Representerar innehållet i SOAP-huvudet. Objekt av den här klassen bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../system/smartptr/)-pekare och använd den pekaren för att skicka den till funktioner som argument. |
| [SoapHeaderAttribute](./soapheaderattribute/) | Anger SOAP-huvudet som XML‑[Web](../system.web/)-tjänstemetoden eller XML‑[Web](../system.web/)-tjänsteklienten kan bearbeta. Objekt av den här klassen bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av den här typen på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid den här klassen i en [System::SmartPtr](../system/smartptr/)-pekare och använd den pekaren för att skicka den till funktioner som argument. |
| [SoapHeaderCollection](./soapheadercollection/) | Innehåller en samling av instanser av klassen [SoapHeader](./soapheader/). |
| [SoapHttpClientProtocol](./soaphttpclientprotocol/) | Klientproxytjänsterna måste ärva denna klass när SOAP används. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller assertionfel. Omslut alltid denna klass i en [System::SmartPtr](../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument. |
| [SoapMessage](./soapmessage/) | Representerar SOAP-meddelandet. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller assertionfel. Omslut alltid denna klass i en [System::SmartPtr](../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument. |
| [WebClientProtocol](./webclientprotocol/) | Denna basklass används i alla XML [Web](../system.web/) tjänsteklientproxys som skapats med ASP.NET. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller assertionfel. Omslut alltid denna klass i en [System::SmartPtr](../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument. |
## Enums

| Enum | Beskrivning |
| --- | --- |
| [SoapHeaderDirection](./soapheaderdirection/) | Enumererar SOAP-huvudriktningarna. |
| [SoapMessageStage](./soapmessagestage/) | Enumererar bearbetningsstegen för SOAP-meddelandena. |
| [SoapParameterStyle](./soapparameterstyle/) | Enumererar parameterformaten i ett SOAP-meddelande. |
| [SoapProtocolVersion](./soapprotocolversion/) | Enumererar versionerna av SOAP. |
| [SoapServiceRoutingStyle](./soapserviceroutingstyle/) | Enumererar alternativ för hur ett SOAP-meddelande dirigeras till XML [Web](../system.web/) tjänsten. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [SoapException](./soapexception/) |  |
