---
title: "Aspose::Font::TextUtils::IFontMorseEncoder::Encode метод"
linktitle: "Encode"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::TextUtils::IFontMorseEncoder::Encode метод. Кодирует текст в коде Морзе и возвращает результат в виде набора глифов (glyphId). Для вычисления алфавита входного текста в C++ используется эвристический анализ."
type: docs
weight: 100
url: /ru/cpp/aspose.font.textutils/ifontmorseencoder/encode/
---
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, char16_t, char16_t) method


Кодирует текст азбукой Морзе и возвращает результат в виде набора глифов (glyphId). Для расчёта алфавита входного текста используется эвристический анализ.

```cpp
virtual System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const System::String\& | Текст для кодирования с помощью кода Морзе |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) для получения глифов, связанных с символами точка и тире, из |
| inputSeparator | char16_t | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |

### ReturnValue

[Glyphs(glyphId)](../../../aspose.font.glyphs/) related to encoded text, ie "... --- ..." for the input text "SOS"

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, char16_t, char16_t) method


Кодирует текст азбукой Морзе и выводит результат в формате PNG. Для расчёта алфавита входного текста используется эвристический анализ.

```cpp
virtual System::SharedPtr<System::IO::Stream> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, double fontSize, Renderers::RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const System::String\& | Текст для кодирования с помощью кода Морзе |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) для получения глифов, связанных с символами точка и тире, из |
| fontSize | double | [Font](../../../aspose.font/font/) размер |
| lineSpacingType | Renderers::RenderingUtils::LineSpacingType | Тип межстрочного интервала. Количество пикселей или процент от высоты шрифта |
| lineSpacingValue | int32_t | Значение межстрочного интервала |
| maxWidth | int32_t | Максимальная ширина изображения в пикселях |
| inputSeparator | char16_t | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |

### ReturnValue

Текст, закодированный кодом Морзе, в формате PNG в виде потока байтов

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [LineSpacingType](../../../aspose.font.renderers/renderingutils/linespacingtype/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IFontMorseEncoder::Encode(const System::String\&, const System::SharedPtr\<IFont\>\&, double, Renderers::RenderingUtils::LineSpacingType, int32_t, int32_t, MorseAlphabets, char16_t, char16_t) method


Кодирует текст азбукой Морзе и выводит результат в формате PNG.

```cpp
virtual System::SharedPtr<System::IO::Stream> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, double fontSize, Renderers::RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const System::String\& | Текст для кодирования с помощью кода Морзе |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) для получения глифов, связанных с символами точка и тире, из |
| fontSize | double | [Font](../../../aspose.font/font/) размер |
| lineSpacingType | Renderers::RenderingUtils::LineSpacingType | Тип межстрочного интервала. Количество пикселей или процент от высоты шрифта |
| lineSpacingValue | int32_t | Значение межстрочного интервала |
| maxWidth | int32_t | Максимальная ширина изображения в пикселях |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | char16_t | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |

### ReturnValue

Текст, закодированный кодом Морзе, в формате PNG в виде потока байтов

## См. также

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


Кодирует текст азбукой Морзе и возвращает результат в виде набора глифов (идентификаторы глифов).

```cpp
virtual System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::TextUtils::IFontMorseEncoder::Encode(const System::String &text, const System::SharedPtr<IFont> &font, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const System::String\& | Текст для кодирования с помощью кода Морзе |
| font | const System::SharedPtr\<IFont\>\& | [Font](../../../aspose.font/font/) для получения глифов, связанных с символами точка и тире, из |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | char16_t | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |

### ReturnValue

[Glyphs(glyphId)](../../../aspose.font.glyphs/) related to encoded text, ie "... --- ..." for the input text "SOS"

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFont](../../../aspose.font/ifont/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IFontMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
