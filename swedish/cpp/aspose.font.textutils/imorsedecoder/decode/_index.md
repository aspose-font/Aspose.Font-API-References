---
title: "Aspose::Font::TextUtils::IMorseDecoder::Decode metod"
linktitle: "Decode"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TextUtils::IMorseDecoder::Decode metod. Avkodar morsekod i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.textutils/imorsedecoder/decode/
---
## IMorseDecoder::Decode method


Avkodar Morse-kod.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseDecoder::Decode(const System::String &morseText, MorseAlphabets alphabet=Aspose::Font::TextUtils::MorseAlphabets::Latin, char16_t inputSeparator=u'/', char16_t outputSeparator=u' ')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| morseText | const System::String\& | Text kodad med morsekod, t.ex. text som "... --- ..."(SOS) |
| alfabet | MorseAlphabets | Alfabet för Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i kodad text |
| outputSeparator | char16_t | Symbol som används för att separera ord i avkodad text |

### ReturnValue

Avkodad text

## Se även

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseDecoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
