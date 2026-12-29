---
title: "Aspose::Font::Ttf::TtfFont::Convert метод"
linktitle: "Конвертировать"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Ttf::TtfFont::Convert метод. Преобразует Font в другой формат в C++."
type: docs
weight: 100
url: /ru/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Преобразует [Font](../../../aspose.font/font/) в другой формат.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Тип формата [Font](../../../aspose.font/font/) для преобразования. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Примечания


Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Преобразует [Font](../../../aspose.font/font/) в другой формат с ограниченным набором символов.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Тип формата [Font](../../../aspose.font/font/) для преобразования. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Коллекция кодов символов, определяющая, какие глифы включены в результирующий шрифт. Передайте null, чтобы преобразовать шрифт без ограничения набора глифов. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Примечания


Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Преобразует шрифт в другой формат с ограниченным набором символов, используя указанные параметры конвертации.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Тип формата [Font](../../../aspose.font/font/) для преобразования. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Коллекция кодов символов, определяющая, какие глифы включены в результирующий шрифт. Передайте null, чтобы преобразовать шрифт без ограничения набора глифов. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Параметры, управляющие процессом преобразования. |

### ReturnValue

Результат преобразования, содержащий преобразованный шрифт и дополнительную информацию, специфичную для преобразования, если доступна

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Преобразует шрифт в другой формат, используя указанные параметры конвертации.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Тип формата [Font](../../../aspose.font/font/) для преобразования. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Параметры, управляющие процессом преобразования. |

### ReturnValue

Результат преобразования, содержащий преобразованный шрифт и дополнительную информацию, специфичную для преобразования, если доступна.
## Примечания


Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
