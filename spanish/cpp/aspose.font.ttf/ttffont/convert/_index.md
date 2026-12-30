---
title: "Aspose::Font::Ttf::TtfFont::Convert método"
linktitle: "Convertir"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Ttf::TtfFont::Convert método. Convierte la Fuente a otro formato en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Convierte el [Font](../../../aspose.font/font/) a otro formato.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de formato del [Font](../../../aspose.font/font/) al que convertir. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Observaciones


Nota: ahora solo se admiten los tipos de fuente TTF y CFF.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Convierte el [Font](../../../aspose.font/font/) a otro formato con un conjunto de caracteres limitado.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de formato del [Font](../../../aspose.font/font/) al que convertir. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Una colección de códigos de caracteres que determina qué glifos se incluyen en la fuente resultante. Pase null para convertir la fuente sin restringir el conjunto de glifos. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Observaciones


Nota: ahora solo se admiten los tipos de fuente TTF y CFF.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Convierte la fuente a otro formato con un conjunto de caracteres limitado usando las opciones de conversión especificadas.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de formato del [Font](../../../aspose.font/font/) al que convertir. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Una colección de códigos de caracteres que determina qué glifos se incluyen en la fuente resultante. Pase null para convertir la fuente sin restringir el conjunto de glifos. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Opciones que controlan el proceso de conversión. |

### ReturnValue

Un resultado de conversión que contiene la fuente convertida y información adicional específica de la conversión, si está disponible

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Convierte la fuente a otro formato usando las opciones de conversión especificadas.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Tipo de formato del [Font](../../../aspose.font/font/) al que convertir. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Opciones que controlan el proceso de conversión. |

### ReturnValue

Un resultado de conversión que contiene la fuente convertida y información adicional específica de la conversión, si está disponible.
## Observaciones


Nota: ahora solo se admiten los tipos de fuente TTF y CFF.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
