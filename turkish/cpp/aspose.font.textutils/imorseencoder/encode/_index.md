---
title: "Aspose::Font::TextUtils::IMorseEncoder::Encode metodu"
linktitle: "Encode"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TextUtils::IMorseEncoder::Encode metodu. Metni Morse kodu ile kodlar. Girdi metninin alfabesini hesaplamak için sezgisel analiz kullanılır. Alfabe, C++'deki ilk kelimeye göre seçilir."
type: docs
weight: 100
url: /tr/cpp/aspose.font.textutils/imorseencoder/encode/
---
## IMorseEncoder::Encode(const System::String\&, char16_t, char16_t) method


Metni Morse kodu ile kodlar. Girdi metninin alfabesini hesaplamak için sezgisel analiz kullanılır. Alfabe, ilk kelimeye göre seçilir.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| text | const System::String\& | Morse kodu ile kodlanacak metin |
| inputSeparator | char16_t | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | char16_t | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### ReturnValue

Kodlanmış metin, yani "... --- ..." giriş metni "SOS" için

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
## IMorseEncoder::Encode(const System::String\&, MorseAlphabets, char16_t, char16_t) method


Metni Morse kodu ile kodlar.

```cpp
virtual System::String Aspose::Font::TextUtils::IMorseEncoder::Encode(const System::String &text, MorseAlphabets alphabet, char16_t inputSeparator=u' ', char16_t outputSeparator=u'/')=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| text | const System::String\& | Morse kodu ile kodlanacak metin |
| alfabe | MorseAlphabets | Morse kodunun alfabesi |
| inputSeparator | char16_t | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | char16_t | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### ReturnValue

Kodlanmış metin, yani "... --- ..." giriş metni "SOS" için

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Enum [MorseAlphabets](../../morsealphabets/)
* Class [IMorseEncoder](../)
* Namespace [Aspose::Font::TextUtils](../../)
* Library [Aspose.Font for C++](../../../)
