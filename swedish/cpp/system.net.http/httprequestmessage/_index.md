---
title: "System::Net::Http::HttpRequestMessage-klass"
linktitle: "HttpRequestMessage"
second_title: "Aspose.Font för C++"
description: "System::Net::Http::HttpRequestMessage-klass. Representerar ett HTTP‑förfrågningsmeddelande. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr‑pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 800
url: /sv/cpp/system.net.http/httprequestmessage/
---
## HttpRequestMessage class


Representerar ett HTTP‑förfrågningsmeddelande. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/)-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)-pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
class HttpRequestMessage : public System::IDisposable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Dispose](./dispose/)() override | Frigör den aktuella instansen. Denna metod frigör också innehållet i HTTP‑förfrågan. |
| [get_Content](./get_content/)() | Hämtar innehållet i HTTP‑förfrågan. |
| [get_Headers](./get_headers/)() | Returnerar HTTP‑innehållsrubrikerna. |
| [get_Method](./get_method/)() | Hämtar HTTP‑förfrågningsmetoden. |
| [get_Properties](./get_properties/)() | Returnerar samlingen av HTTP‑förfrågningsegenskaperna. |
| [get_RequestUri](./get_requesturi/)() | Hämtar URI:n för den begärda resursen. |
| [get_Version](./get_version/)() | RTTI-information. |
| [HttpRequestMessage](./httprequestmessage/)() | Skapar en ny instans. |
| [HttpRequestMessage](./httprequestmessage/)(System::SharedPtr\<HttpMethod\>, System::SharedPtr\<Uri\>) | Skapar en ny instans. |
| [HttpRequestMessage](./httprequestmessage/)(System::SharedPtr\<HttpMethod\>, String) | Skapar en ny instans. |
| [MarkAsSent](./markassent/)() | Markerar den aktuella förfrågan som skickad. |
| [set_Content](./set_content/)(System::SharedPtr\<HttpContent\>) | Ställer in innehållet i HTTP‑förfrågan. |
| [set_Method](./set_method/)(System::SharedPtr\<HttpMethod\>) | Ställer in HTTP‑förfrågningsmetoden. |
| [set_RequestUri](./set_requesturi/)(System::SharedPtr\<Uri\>) | Ställer in URI:n för den begärda resursen. |
| [set_Version](./set_version/)(System::Version) | Ställer in HTTP‑versionen. |
| [ToString](./tostring/)() const override | Analog till C# [Object.ToString()](../../system/object/tostring/) metod. Möjliggör konvertering av anpassade objekt till sträng. |
## Se även

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Net::Http](../)
* Library [Aspose.Font for C++](../../)
