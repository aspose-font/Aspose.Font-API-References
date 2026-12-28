---
title: "System::Net::Http::HttpMessageInvoker-klass"
linktitle: "HttpMessageInvoker"
second_title: "Aspose.Font för C++"
description: "System::Net::Http::HttpMessageInvoker-klass. Tillåter applikationer att anropa Send‑metoden på en HTTP‑hanteringskedja. Objekt av denna klass bör endast allokeras med hjälp av System::MakeObject() funktion. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körningsfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr pekare och använd den för att skicka den till funktioner som argument i C++."
type: docs
weight: 600
url: /sv/cpp/system.net.http/httpmessageinvoker/
---
## HttpMessageInvoker class


Tillåter applikationer att anropa Send‑metoden på en HTTP‑hanteringskedja. Objekt av denna klass bör endast allokeras med hjälp av [System::MakeObject()](../../system/makeobject/) funktion. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körningsfel eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd den för att skicka den till funktioner som argument.

```cpp
class HttpMessageInvoker : public System::IDisposable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Dispose](./dispose/)() override | Avslutar den aktuella instansen. Denna metod avslutar också hanteraren om det krävs. |
| [HttpMessageInvoker](./httpmessageinvoker/)(System::SharedPtr\<HttpMessageHandler\>) | RTTI-information. |
| [HttpMessageInvoker](./httpmessageinvoker/)(System::SharedPtr\<HttpMessageHandler\>, bool) | Skapar en ny instans. |
| virtual [Send](./send/)(System::SharedPtr\<HttpRequestMessage\>) | Skickar den specificerade begäran. |
## Se även

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Net::Http](../)
* Library [Aspose.Font for C++](../../)
