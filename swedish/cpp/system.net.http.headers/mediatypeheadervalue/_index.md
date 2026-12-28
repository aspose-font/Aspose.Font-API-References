---
title: "System::Net::Http::Headers::MediaTypeHeaderValue klass"
linktitle: "MediaTypeHeaderValue"
second_title: "Aspose.Font för C++"
description: "System::Net::Http::Headers::MediaTypeHeaderValue klass. Representerar en MIME-typ i värdet av ''Content-Type''-huvudet. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 1200
url: /sv/cpp/system.net.http.headers/mediatypeheadervalue/
---
## MediaTypeHeaderValue class


Representerar en MIME-typ i värdet av 'Content-Type'-huvudet. Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class MediaTypeHeaderValue : public virtual System::ICloneable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override | Jämför objekt med C# [Object.Equals](../../system/object/equals/) semantik. |
| [get_CharSet](./get_charset/)() | RTTI-information. |
| [get_MediaType](./get_mediatype/)() | Hämtar ett värde för media-typ‑huvudet. |
| [get_Parameters](./get_parameters/)() | Returnerar värdeparametrarna för media-typ‑huvudet. |
| [GetHashCode](./gethashcode/)() const override | Analog till C#-metoden [Object.GetHashCode()](../../system/object/gethashcode/). Möjliggör hashning av anpassade objekt. |
| static [GetMediaTypeLength](./getmediatypelength/)(String, int32_t, HeaderFunc\<System::SharedPtr\<MediaTypeHeaderValue\>\>, System::SharedPtr\<MediaTypeHeaderValue\>\&) | Konverterar en angiven sträng från det specificerade indexet till en instans av klassen [MediaTypeHeaderValue](./). |
| [MediaTypeHeaderValue](./mediatypeheadervalue/)() | Skapar en ny instans. |
| [MediaTypeHeaderValue](./mediatypeheadervalue/)(String) | Skapar en ny instans. |
| static [Parse](./parse/)(String) | Konverterar en angiven sträng till en instans av klassen [MediaTypeHeaderValue](./). |
| [set_CharSet](./set_charset/)(String) | Ställer in en teckenuppsättning. |
| [set_MediaType](./set_mediatype/)(String) | Ställer in ett värde för media-typ‑huvudet. |
| [ToString](./tostring/)() const override | Analog till C# [Object.ToString()](../../system/object/tostring/) metod. Möjliggör konvertering av anpassade objekt till sträng. |
| static [TryParse](./tryparse/)(String, System::SharedPtr\<MediaTypeHeaderValue\>\&) | Försöker konvertera en angiven sträng till en instans av klassen [MediaTypeHeaderValue](./). |
## Se även

* Class [ICloneable](../../system/icloneable/)
* Namespace [System::Net::Http::Headers](../)
* Library [Aspose.Font for C++](../../)
