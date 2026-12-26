---
title: "Метод Aspose::Font::TextUtils::IMorseDecoder::Decode"
linktitle: "Decode"
second_title: "Aspose.Font для C++"
description: "Метод Aspose::Font::TextUtils::IMorseDecoder::Decode. Расшифровывает азбуку Морзе в C++."
type: docs
weight: 100
url: /ru/cpp/aspose.font.textutils/imorsedecoder/decode/
---
## IMorseDecoder::Decode method


Расшифровывает код Морзе.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseDecoder::Decode(const System::String &morseText, MorseAlphabets alphabet=Aspose::Font::TextUtils::MorseAlphabets::Latin, char16_t inputSeparator=u'/', char16_t outputSeparator=u' ')=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| morseText | const System::String\& | Текст, закодированный азбукой Морзе, например "... --- ..." (SOS) |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | char16_t | Символ, используемый для разделения слов в закодированном тексте |
| outputSeparator | char16_t | Символ, используемый для разделения слов в декодированном тексте |

### ReturnValue

Декодированный текст

## См. также

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseDecoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
