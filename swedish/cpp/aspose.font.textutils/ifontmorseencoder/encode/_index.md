---
title: "Aspose::Font::TextUtils::IFontMorseEncoder::Encode metod"
linktitle: "Koda"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TextUtils::IFontMorseEncoder::Encode metod. Kodar text i Morsekod och returnerar resultatet som en uppsättning glyfer (glyphId). Heuristisk analys används för att beräkna alfabetet för indatatexten i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.textutils/ifontmorseencoder/encode/
---
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, char16_t, char16_t) method


Kodar text i Morse-kod och returnerar resultatet som en uppsättning glyfer (glyphId). Heuristisk analys används för att beräkna alfabetet för indatatexten.

```cpp
virtual System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const System::String\& | Text att koda med Morsekod |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) för att hämta glyfer relaterade till symbolerna punkt och streck från |
| inputSeparator | char16_t | Symbol som används för att separera ord i indatatext |
| outputSeparator | char16_t | Symbol som används för att separera ord i kodad text |

### ReturnValue

[Glyphs(glyphId)](../../../aspose.font.glyphs/) related to encoded text, ie "... --- ..." for the input text "SOS"

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, char16_t, char16_t) method


Kodar text i Morse-kod och ritar resultatet i PNG-format. Heuristisk analys används för att beräkna alfabetet för indatatexten.

```cpp
virtual System::SharedPtr<System::IO::Stream> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, double fontSize, Renderers::RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const System::String\& | Text att koda med Morsekod |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) för att hämta glyfer relaterade till symbolerna punkt och streck från |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |
| lineSpacingType | Renderers::RenderingUtils::LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckensnittshöjd |
| lineSpacingValue | int32_t | Värde för radavstånd |
| maxWidth | int32_t | Maximal bredd i pixlar för bilden |
| inputSeparator | char16_t | Symbol som används för att separera ord i indatatext |
| outputSeparator | char16_t | Symbol som används för att separera ord i kodad text |

### ReturnValue

Text, kodad med Morsekod, i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [LineSpacingType](../../../aspose.font.renderers/renderingutils/linespacingtype/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, MorseAlphabets, char16_t, char16_t) method


Kodar text med Morse-kod och ritar resultatet i PNG-format.

```cpp
virtual System::SharedPtr<System::IO::Stream> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, double fontSize, Renderers::RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const System::String\& | Text att koda med Morsekod |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) för att hämta glyfer relaterade till symbolerna punkt och streck från |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |
| lineSpacingType | Renderers::RenderingUtils::LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckensnittshöjd |
| lineSpacingValue | int32_t | Värde för radavstånd |
| maxWidth | int32_t | Maximal bredd i pixlar för bilden |
| alfabet | MorseAlphabets | Alfabet för Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i indatatext |
| outputSeparator | char16_t | Symbol som används för att separera ord i kodad text |

### ReturnValue

Text, kodad med Morsekod, i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [LineSpacingType](../../../aspose.font.renderers/renderingutils/linespacingtype/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, MorseAlphabets, char16_t, char16_t) method


Kodar text med Morse-kod och returnerar resultatet som en uppsättning glyfer (glyfidenterifierare).

```cpp
virtual System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const System::String\& | Text att koda med Morsekod |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) för att hämta glyfer relaterade till symbolerna punkt och streck från |
| alfabet | MorseAlphabets | Alfabet för Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i indatatext |
| outputSeparator | char16_t | Symbol som används för att separera ord i kodad text |

### ReturnValue

[Glyphs(glyphId)](../../../aspose.font.glyphs/) related to encoded text, ie "... --- ..." for the input text "SOS"

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
