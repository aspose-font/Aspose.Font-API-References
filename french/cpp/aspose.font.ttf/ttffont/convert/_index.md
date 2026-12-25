---
title: "Aspose::Font::Ttf::TtfFont::Convert méthode"
linktitle: "Convertir"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Ttf::TtfFont::Convert méthode. Convertit la police en un autre format en C++."
type: docs
weight: 100
url: /fr/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Convertit le [Font](../../../aspose.font/font/) en un autre format.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | type de format du [Font](../../../aspose.font/font/) à convertir. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Remarques


Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Convertit le [Font](../../../aspose.font/font/) en un autre format avec un jeu de caractères limité.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | type de format du [Font](../../../aspose.font/font/) à convertir. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Une collection de codes de caractères qui détermine quels glyphes sont inclus dans la police résultante. Passez null pour convertir la police sans restreindre l'ensemble des glyphes. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Remarques


Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Convertit la police dans un autre format avec un jeu de caractères limité en utilisant les options de conversion spécifiées.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | type de format du [Font](../../../aspose.font/font/) à convertir. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Une collection de codes de caractères qui détermine quels glyphes sont inclus dans la police résultante. Passez null pour convertir la police sans restreindre l'ensemble des glyphes. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Options qui contrôlent le processus de conversion. |

### ReturnValue

Un résultat de conversion contenant la police convertie et des informations supplémentaires spécifiques à la conversion, si disponibles

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Convertit la police dans un autre format en utilisant les options de conversion spécifiées.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | type de format du [Font](../../../aspose.font/font/) à convertir. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Options qui contrôlent le processus de conversion. |

### ReturnValue

Un résultat de conversion contenant la police convertie et des informations supplémentaires spécifiques à la conversion, si disponibles.
## Remarques


Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
