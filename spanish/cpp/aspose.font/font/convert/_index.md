---
title: "Aspose::Font::Font::Convert método"
linktitle: "Convertir"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Font::Convert método. Convierte el Font a otro formato en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Convierte el [Font](../) a otro formato.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de formato del [Font](../) al que convertir. |

### ReturnValue

[Font](../) converted into new format.
## Observaciones


Nota: ahora solo se admiten los tipos de fuente TTF y CFF.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Convierte la fuente a otro formato usando las opciones de conversión especificadas.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de formato del [Font](../) al que convertir. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Opciones que controlan el proceso de conversión. |

### ReturnValue

Un resultado de conversión que contiene la fuente convertida y información adicional específica de la conversión, si está disponible.
## Observaciones


Nota: ahora solo se admiten los tipos de fuente TTF y CFF.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
