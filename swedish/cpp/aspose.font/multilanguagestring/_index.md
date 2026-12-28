---
title: "Aspose::Font::MultiLanguageString class"
linktitle: "MultiLanguageString"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::MultiLanguageString class. Representerar flerspråkig sträng i C++."
type: docs
weight: 2800
url: /sv/cpp/aspose.font/multilanguagestring/
---
## MultiLanguageString class


Representerar flerspråkig sträng.

```cpp
class MultiLanguageString : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AddLanguageString](./addlanguagestring/)(const System::String\&, int32_t) | Lägger till sträng för specifikt språk. |
| [ContainsString](./containsstring/)(const System::String\&) | Returnerar true om strängen finns i alla språksträngar. |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | Returnerar true om objekten anses vara lika. |
| [get_IsEmpty](./get_isempty/)() | True, om [MultiLanguageString](./) inte har språksträngar. |
| [GetAllLanguageIds](./getalllanguageids/)() | Hämtar språkidentifierare för alla strängar eller tom array om inga strängar finns. |
| [GetAllStrings](./getallstrings/)() | Returnerar alla strängar för alla språk. |
| [GetEnglishString](./getenglishstring/)() | Returnerar engelsk sträng om den finns. Annars returneras den första icke‑engelska strängen. |
| [GetHashCode](./gethashcode/)() const override | GetHashCode-implementation. |
| [GetStringForLanguageId](./getstringforlanguageid/)(int32_t) | Returnerar strängen som motsvarar den angivna språkidentifieraren, om den finns. Annars en tom sträng. |
| [MultiLanguageString](./multilanguagestring/)() | Skapar en tom flerspråkig sträng. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
