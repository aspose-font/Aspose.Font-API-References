---
title: "Aspose::Font::Ttf::TtfFont::Convert metodu"
linktitle: "Dönüştür"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Ttf::TtfFont::Convert metodu. Fontu C++'ta başka bir formata dönüştürür."
type: docs
weight: 100
url: /tr/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


[Font](../../../aspose.font/font/) başka bir formata dönüştürür.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) dönüştürülecek format türü. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Açıklamalar


Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


[Font](../../../aspose.font/font/) sınırlı karakter kümesiyle başka bir formata dönüştürür.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) dönüştürülecek format türü. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Sonuç fontunda hangi gliflerin dahil edileceğini belirleyen karakter kodları koleksiyonu. Glif kümesini kısıtlamadan fontu dönüştürmek için null geçirin. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Açıklamalar


Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Belirtilen dönüşüm seçeneklerini kullanarak sınırlı karakter kümesiyle yazı tipini başka bir biçime dönüştürür.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) dönüştürülecek format türü. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Sonuç fontunda hangi gliflerin dahil edileceğini belirleyen karakter kodları koleksiyonu. Glif kümesini kısıtlamadan fontu dönüştürmek için null geçirin. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Dönüştürme sürecini kontrol eden seçenekler. |

### ReturnValue

Mevcutsa, dönüştürülmüş fontu ve ek dönüşüm‑özel bilgileri içeren bir dönüşüm sonucu.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Yazı tipini belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) dönüştürülecek format türü. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Dönüştürme sürecini kontrol eden seçenekler. |

### ReturnValue

Mevcutsa, dönüştürülmüş fontu ve ek dönüşüm‑özel bilgileri içeren bir dönüşüm sonucu.
## Açıklamalar


Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
