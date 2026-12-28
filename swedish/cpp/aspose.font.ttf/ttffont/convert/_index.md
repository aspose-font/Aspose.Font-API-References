---
title: "Aspose::Font::Ttf::TtfFont::Convert‑metod"
linktitle: "Convert"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfFont::Convert‑metod. Konverterar teckensnittet till ett annat format i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Konverterar [Font](../../../aspose.font/font/) till ett annat format.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) formattyp att konvertera till. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Anmärkningar


Obs: TTF‑ och CFF‑teckensnittstyper stöds nu endast.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Konverterar [Font](../../../aspose.font/font/) till ett annat format med begränsad teckenuppsättning.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) formattyp att konvertera till. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | En samling av teckenkoder som bestämmer vilka glyfer som inkluderas i det resulterande teckensnittet. Skicka null för att konvertera teckensnittet utan att begränsa glyfuppsättningen. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Anmärkningar


Obs: TTF‑ och CFF‑teckensnittstyper stöds nu endast.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Konverterar typsnittet till ett annat format med begränsad teckenuppsättning med de angivna konverteringsalternativen.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) formattyp att konvertera till. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | En samling av teckenkoder som bestämmer vilka glyfer som inkluderas i det resulterande teckensnittet. Skicka null för att konvertera teckensnittet utan att begränsa glyfuppsättningen. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Alternativ som styr konverteringsprocessen. |

### ReturnValue

Ett konverteringsresultat som innehåller det konverterade teckensnittet och ytterligare konverteringsspecifik information, om den finns tillgänglig

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Konverterar typsnittet till ett annat format med de angivna konverteringsalternativen.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../../../aspose.font/font/) formattyp att konvertera till. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Alternativ som styr konverteringsprocessen. |

### ReturnValue

Ett konverteringsresultat som innehåller det konverterade teckensnittet och ytterligare konverteringsspecifik information, om den finns tillgänglig.
## Anmärkningar


Obs: TTF‑ och CFF‑teckensnittstyper stöds nu endast.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
