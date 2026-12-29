---
title: "Aspose::Font::TextUtils::IFontMorseDecoder::Decode metod"
linktitle: "Decode"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TextUtils::IFontMorseDecoder::Decode metod. Avkodar Morsekod och ritar resultatet i PNG-format i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.textutils/ifontmorsedecoder/decode/
---
## IFontMorseDecoder::Decode(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, MorseAlphabets, char16_t, char16_t) method


Avkodar Morse-kod och ritar resultatet i PNG-format.

```cpp
virtual System::SharedPtr<System::IO::Stream> Aspose::Font::TextUtils::IFontMorseDecoder::Decode(const System::String &morseText, const System::SharedPtr<IFont> &font, double fontSize, Renderers::RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth, MorseAlphabets alphabet=Aspose::Font::TextUtils::MorseAlphabets::Latin, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| morseText | const System::String\& | Text kodad med morsekod, t.ex. text som "... --- ..."(SOS) |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) för att hämta glyfer relaterade till avkodad text från |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |
| lineSpacingType | Renderers::RenderingUtils::LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckensnittshöjd |
| lineSpacingValue | int32_t | Värde för radavstånd |
| maxWidth | int32_t | Maximal bredd i pixlar för bilden |
| alfabet | MorseAlphabets | Alfabet för Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i kodad text |
| outputSeparator | char16_t | Symbol som används för att separera ord i avkodad text |

### ReturnValue

Avkodad text i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [LineSpacingType](../../../aspose.font.renderers/renderingutils/linespacingtype/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IFontMorseDecoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IFontMorseDecoder::Decode(const System::String\&, const System::SharedPtr\<IFont\>\&, MorseAlphabets, char16_t, char16_t) method


Avkodar Morse-kod till glyfer i det angivna teckensnittet.

```cpp
virtual System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::TextUtils::IFontMorseDecoder::Decode(const System::String &morseText, const System::SharedPtr<IFont> &font, MorseAlphabets alphabet=Aspose::Font::TextUtils::MorseAlphabets::Latin, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| morseText | const System::String\& | Text kodad med morsekod, t.ex. text som "... --- ..."(SOS) |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) för att hämta glyfer relaterade till avkodad text från |
| alfabet | MorseAlphabets | Alfabet för Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i kodad text |
| outputSeparator | char16_t | Symbol som används för att separera ord i avkodad text |

### ReturnValue

[Glyphs](../../../aspose.font.glyphs/) (glyph identifiers) related to decoded text

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IFontMorseDecoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
