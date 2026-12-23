---
title: "Aspose::Font::Ttf::TtfFont::Convert method"
linktitle: "转换"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Ttf::TtfFont::Convert 方法。将 Font 转换为 C++ 中的另一种格式。"
type: docs
weight: 100
url: /zh/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


将 [Font](../../../aspose.font/font/) 转换为另一种格式。

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) 要转换的格式类型。 |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## 备注


注意：目前仅支持 TTF 和 CFF 字体类型。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


将 [Font](../../../aspose.font/font/) 转换为带有限字符集的另一种格式。

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) 要转换的格式类型。 |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | 字符代码的集合，用于确定结果字体中包含哪些字形。传入 null 可在不限制字形集的情况下转换字体。 |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## 备注


注意：目前仅支持 TTF 和 CFF 字体类型。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


使用指定的转换选项，将字体转换为具有受限字符集的另一种格式。

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) 要转换的格式类型。 |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | 字符代码的集合，用于确定结果字体中包含哪些字形。传入 null 可在不限制字形集的情况下转换字体。 |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | 控制转换过程的选项。 |

### ReturnValue

一个转换结果，包含已转换的字体以及（如果可用）额外的特定于转换的信息。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


使用指定的转换选项将字体转换为另一种格式。

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) 要转换的格式类型。 |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | 控制转换过程的选项。 |

### ReturnValue

一个转换结果，包含已转换的字体以及（如果可用）额外的特定于转换的信息。
## 备注


注意：目前仅支持 TTF 和 CFF 字体类型。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
