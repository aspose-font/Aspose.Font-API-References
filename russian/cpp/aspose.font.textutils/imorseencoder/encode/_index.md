---
title: "Aspose::Font::TextUtils::IMorseEncoder::Encode метод"
linktitle: "Encode"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::TextUtils::IMorseEncoder::Encode метод. Кодирует текст с помощью кода Морзе. Для вычисления алфавита входного текста используется эвристический анализ. Алфавит выбирается по первому слову в C++."
type: docs
weight: 100
url: /ru/cpp/aspose.font.textutils/imorseencoder/encode/
---
## IMorseEncoder::Encode(const System::String\&, char16_t, char16_t) method


Кодирует текст в код Морзе. Для расчёта алфавита входного текста используется эвристический анализ. Алфавит выбирается по первому слову.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const System::String\& | Текст для кодирования с помощью кода Морзе |
| inputSeparator | char16_t | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |

### ReturnValue

Закодированный текст, например "... --- ..." для входного текста "SOS"

## См. также

* Class [String](../../../system/string/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IMorseEncoder::Encode(const System::String\&, MorseAlphabets, char16_t, char16_t) method


Кодирует текст в код Морзе.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const System::String\& | Текст для кодирования с помощью кода Морзе |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | char16_t | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |

### ReturnValue

Закодированный текст, например "... --- ..." для входного текста "SOS"

## См. также

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
