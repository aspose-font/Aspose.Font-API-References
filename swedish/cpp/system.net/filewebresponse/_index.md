---
title: "System::Net::FileWebResponse-klass"
linktitle: "FileWebResponse"
second_title: "Aspose.Font för C++"
description: "System::Net::FileWebResponse-klass. Tillhandahåller en implementation av den abstrakta klassen WebResponse för att arbeta med filsystemet. Objekt av denna klass bör endast allokeras med funktionen System::MakeObject(). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omge alltid denna klass med en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 1200
url: /sv/cpp/system.net/filewebresponse/
---
## FileWebResponse class


Tillhandahåller en implementation av den abstrakta klassen [WebResponse](../webresponse/) för att arbeta med filsystemet. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omge alltid denna klass med en [System::SmartPtr](../../system/smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class FileWebResponse : public System::Net::WebResponse
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Close](./close/)() override | Stänger svarströmmen. |
| [FileWebResponse](./filewebresponse/)(System::SharedPtr\<Uri\>) | Skapar en ny instans. |
| [get_ContentLength](./get_contentlength/)() override | RTTI-information. |
| [get_ContentType](./get_contenttype/)() override | Returnerar resursens MIME‑typ. |
| [get_Headers](./get_headers/)() override | Returnerar samlingen av rubriker som är associerade med det aktuella svaret. |
| [get_ResponseUri](./get_responseuri/)() override | Returnerar resursens URI. |
| [get_SupportsHeaders](./get_supportsheaders/)() override | Returnerar ett värde som indikerar om det aktuella svaret stödjer rubriker. |
| [GetResponseStream](./getresponsestream/)() override | Returnerar svarströmmen. |
## Se även

* Class [WebResponse](../webresponse/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
