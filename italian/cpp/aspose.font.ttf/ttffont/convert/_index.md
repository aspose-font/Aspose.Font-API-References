---
title: "Aspose::Font::Ttf::TtfFont::Convert metodo"
linktitle: "Converti"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Ttf::TtfFont::Convert metodo. Converte il Font in un altro formato in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Converte il [Font](../../../aspose.font/font/) in un altro formato.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo di formato del [Font](../../../aspose.font/font/) in cui convertire. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Osservazioni


Nota: i tipi di font TTF e CFF sono ora supportati solo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Converte il [Font](../../../aspose.font/font/) in un altro formato con un set di caratteri limitato.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo di formato del [Font](../../../aspose.font/font/) in cui convertire. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Una collezione di codici carattere che determina quali glifi sono inclusi nel font risultante. Passare null per convertire il font senza limitare il set di glifi. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Osservazioni


Nota: i tipi di font TTF e CFF sono ora supportati solo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Converte il font in un altro formato con un set di caratteri limitato utilizzando le opzioni di conversione specificate.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo di formato del [Font](../../../aspose.font/font/) in cui convertire. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Una collezione di codici carattere che determina quali glifi sono inclusi nel font risultante. Passare null per convertire il font senza limitare il set di glifi. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Opzioni che controllano il processo di conversione. |

### ReturnValue

Un risultato di conversione contenente il font convertito e informazioni aggiuntive specifiche della conversione, se disponibili

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Converte il font in un altro formato utilizzando le opzioni di conversione specificate.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo di formato del [Font](../../../aspose.font/font/) in cui convertire. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Opzioni che controllano il processo di conversione. |

### ReturnValue

Un risultato di conversione contenente il font convertito e informazioni aggiuntive specifiche della conversione, se disponibili.
## Osservazioni


Nota: i tipi di font TTF e CFF sono ora supportati solo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
