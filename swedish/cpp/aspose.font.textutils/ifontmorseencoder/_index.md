---
title: "Aspose::Font::TextUtils::IFontMorseEncoder-klass"
linktitle: "IFontMorseEncoder"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TextUtils::IFontMorseEncoder-klass. Deklarerar funktionalitet för att koda text med Morse-kod och få resultatet som teckensnittsglyfer i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.textutils/ifontmorseencoder/
---
## IFontMorseEncoder class


Deklarerar funktionalitet för att koda text med Morse-kod och få resultatet som teckensnittsglyfer.

```cpp
class IFontMorseEncoder : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [Encode](./encode/)(const System::String\&, const System::SharedPtr\<IFont\>\&, MorseAlphabets, char16_t, char16_t) | Kodar text med Morse-kod och returnerar resultatet som en uppsättning glyfer (glyfidenterifierare). |
| virtual [Encode](./encode/)(const System::String\&, const System::SharedPtr\<IFont\>\&, char16_t, char16_t) | Kodar text i Morse-kod och returnerar resultatet som en uppsättning glyfer (glyphId). Heuristisk analys används för att beräkna alfabetet för indatatexten. |
| virtual [Encode](./encode/)(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, MorseAlphabets, char16_t, char16_t) | Kodar text med Morse-kod och ritar resultatet i PNG-format. |
| virtual [Encode](./encode/)(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, char16_t, char16_t) | Kodar text i Morse-kod och ritar resultatet i PNG-format. Heuristisk analys används för att beräkna alfabetet för indatatexten. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TextUtils](../)
* Library [Aspose.Font for C++](../../)
