---
title: "Aspose::Font::Font::Convert méthode"
linktitle: "Convertir"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Font::Convert méthode. Convertit la Font en un autre format en C++."
type: docs
weight: 100
url: /fr/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Convertit le [Font](../) en un autre format.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Type de format du [Font](../) dans lequel convertir. |

### ReturnValue

[Font](../) converted into new format.
## Remarques


Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Convertit la police dans un autre format en utilisant les options de conversion spécifiées.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Type de format du [Font](../) dans lequel convertir. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Options qui contrôlent le processus de conversion. |

### ReturnValue

Un résultat de conversion contenant la police convertie et des informations supplémentaires spécifiques à la conversion, si disponibles.
## Remarques


Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
