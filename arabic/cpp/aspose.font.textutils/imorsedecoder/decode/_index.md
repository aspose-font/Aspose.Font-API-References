---
title: "Aspose::Font::TextUtils::IMorseDecoder::Decode طريقة"
linktitle: "Decode"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::TextUtils::IMorseDecoder::Decode طريقة. يفك شفرة مورس في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.textutils/imorsedecoder/decode/
---
## IMorseDecoder::Decode method


يفك شفرة مورس.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseDecoder::Decode(const System::String &morseText, MorseAlphabets alphabet=Aspose::Font::TextUtils::MorseAlphabets::Latin, char16_t inputSeparator=u'/', char16_t outputSeparator=u' ')=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| morseText | const System::String\& | نص مشفر بشيفرة مورس، أي نص مثل "... --- ..."(SOS) |
| الأبجدية | MorseAlphabets | أبجدية شيفرة مورس |
| inputSeparator | char16_t | الرمز المستخدم لفصل الكلمات في النص المشفر |
| outputSeparator | char16_t | الرمز المستخدم لفصل الكلمات في النص المفكك |

### ReturnValue

نص مفكك

## انظر أيضًا

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseDecoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
