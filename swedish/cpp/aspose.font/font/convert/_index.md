---
title: "Aspose::Font::Font::Convert metod"
linktitle: "Convert"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Font::Convert metod. Konverterar Font till ett annat format i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Konverterar [Font](../) till ett annat format.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) formattyp att konvertera till. |

### ReturnValue

[Font](../) converted into new format.
## Anmärkningar


Obs: TTF‑ och CFF‑teckensnittstyper stöds nu endast.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Konverterar typsnittet till ett annat format med de angivna konverteringsalternativen.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) formattyp att konvertera till. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Alternativ som styr konverteringsprocessen. |

### ReturnValue

Ett konverteringsresultat som innehåller det konverterade teckensnittet och ytterligare konverteringsspecifik information, om den finns tillgänglig.
## Anmärkningar


Obs: TTF‑ och CFF‑teckensnittstyper stöds nu endast.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
