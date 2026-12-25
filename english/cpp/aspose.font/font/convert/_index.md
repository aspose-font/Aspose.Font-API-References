---
title: Aspose::Font::Font::Convert method
linktitle: Convert
second_title: Aspose.Font for C++
description: 'Aspose::Font::Font::Convert method. Converts the Font into another format in C++.'
type: docs
weight: 100
url: /cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Converts the [Font](../) into another format.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) format type to convert into. |

### ReturnValue

[Font](../) converted into new format.
## Remarks


Note: TTF and CFF font types are now supported only. 

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Converts the font into another format using the specified conversion options.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) format type to convert into. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Options that control the conversion process. |

### ReturnValue

A conversion result containing the converted font and additional conversion-specific information, if available.
## Remarks


Note: TTF and CFF font types are now supported only. 

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
