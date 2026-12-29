---
title: "метод Aspose::Font::Font::Convert"
linktitle: "Конвертировать"
second_title: "Aspose.Font для C++"
description: "метод Aspose::Font::Font::Convert. Преобразует шрифт в другой формат в C++."
type: docs
weight: 100
url: /ru/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Преобразует [Font](../) в другой формат.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Тип формата [Font](../), в который нужно преобразовать. |

### ReturnValue

[Font](../) converted into new format.
## Примечания


Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Преобразует шрифт в другой формат, используя указанные параметры конвертации.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Тип формата [Font](../), в который нужно преобразовать. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Параметры, управляющие процессом преобразования. |

### ReturnValue

Результат преобразования, содержащий преобразованный шрифт и дополнительную информацию, специфичную для преобразования, если доступна.
## Примечания


Примечание: типы шрифтов TTF и CFF теперь поддерживаются только.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
