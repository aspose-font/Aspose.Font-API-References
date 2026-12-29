---
title: "Aspose::Font::Font::Convert metodu"
linktitle: "Dönüştür"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Font::Convert metodu. Fontu C++'ta başka bir formata dönüştürür."
type: docs
weight: 100
url: /tr/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


[Font](../) öğesini başka bir formata dönüştürür.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) dönüştürülecek format türü. |

### ReturnValue

[Font](../) converted into new format.
## Açıklamalar


Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Yazı tipini belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) dönüştürülecek format türü. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Dönüştürme sürecini kontrol eden seçenekler. |

### ReturnValue

Mevcutsa, dönüştürülmüş fontu ve ek dönüşüm‑özel bilgileri içeren bir dönüşüm sonucu.
## Açıklamalar


Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
