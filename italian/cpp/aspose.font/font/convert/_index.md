---
title: "Aspose::Font::Font::Convert metodo"
linktitle: "Converti"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Font::Convert metodo. Converte il Font in un altro formato in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Converte il [Font](../) in un altro formato.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo di formato [Font](../) in cui convertire. |

### ReturnValue

[Font](../) converted into new format.
## Osservazioni


Nota: i tipi di font TTF e CFF sono ora supportati solo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Converte il font in un altro formato utilizzando le opzioni di conversione specificate.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo di formato [Font](../) in cui convertire. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Opzioni che controllano il processo di conversione. |

### ReturnValue

Un risultato di conversione contenente il font convertito e informazioni aggiuntive specifiche della conversione, se disponibili.
## Osservazioni


Nota: i tipi di font TTF e CFF sono ora supportati solo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
