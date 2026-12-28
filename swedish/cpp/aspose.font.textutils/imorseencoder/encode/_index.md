---
title: "Aspose::Font::TextUtils::IMorseEncoder::Encode metod"
linktitle: "Koda"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TextUtils::IMorseEncoder::Encode metod. Kodar text med Morsekod. Heuristisk analys används för att beräkna alfabetet för indatatexten. Alfabetet väljs av det första ordet i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.textutils/imorseencoder/encode/
---
## IMorseEncoder::Encode(const System::String\&, char16_t, char16_t) method


Kodar text med Morse-kod. Heuristisk analys används för att beräkna alfabetet för indatatexten. Alfabetet väljs av det första ordet.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const System::String\& | Text att koda med Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i indatatext |
| outputSeparator | char16_t | Symbol som används för att separera ord i kodad text |

### ReturnValue

Kodad text, t.ex. "... --- ..." för indatatexten "SOS"

## Se även

* Class [String](../../../system/string/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IMorseEncoder::Encode(const System::String\&, MorseAlphabets, char16_t, char16_t) method


Kodar text med Morse-kod.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const System::String\& | Text att koda med Morsekod |
| alfabet | MorseAlphabets | Alfabet för Morsekod |
| inputSeparator | char16_t | Symbol som används för att separera ord i indatatext |
| outputSeparator | char16_t | Symbol som används för att separera ord i kodad text |

### ReturnValue

Kodad text, t.ex. "... --- ..." för indatatexten "SOS"

## Se även

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
