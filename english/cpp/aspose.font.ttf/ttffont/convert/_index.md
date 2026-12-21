---
title: Aspose::Font::Ttf::TtfFont::Convert method
linktitle: Convert
second_title: Aspose.Font for C++
description: 'Aspose::Font::Ttf::TtfFont::Convert method. Converts the Font into another format in C++.'
type: docs
weight: 100
url: /cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Converts the [Font](../../../aspose.font/font/) into another format.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) format type to convert into. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Remarks


Note: TTF and CFF font types are now supported only. 

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Converts the [Font](../../../aspose.font/font/) into another format with limiting character set.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) format type to convert into. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | A collection of character codes that determines which glyphs are included in the resulting font. Pass null to convert the font without restricting the glyph set. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Remarks


Note: TTF and CFF font types are now supported only. 

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Converts the font into another format with limiting character set using the specified conversion options.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) format type to convert into. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | A collection of character codes that determines which glyphs are included in the resulting font. Pass null to convert the font without restricting the glyph set. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Options that control the conversion process. |

### ReturnValue

A conversion result containing the converted font and additional conversion-specific information, if available

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Converts the font into another format using the specified conversion options.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) format type to convert into. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Options that control the conversion process. |

### ReturnValue

A conversion result containing the converted font and additional conversion-specific information, if available.
## Remarks


Note: TTF and CFF font types are now supported only. 

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
