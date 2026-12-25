---
title: "Aspose::Font::Ttf::TtfFont::Convert method"
linktitle: "Convert"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Ttf::TtfFont::Convert-Methode. Konvertiert das Font in ein anderes Format in C++."
type: docs
weight: 100
url: /de/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


Konvertiert das [Font](../../../aspose.font/font/) in ein anderes Format.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Das [Font](../../../aspose.font/font/)-Format, in das konvertiert werden soll. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Hinweise


Hinweis: TTF- und CFF-Schriftarten werden derzeit nur unterstützt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


Konvertiert das [Font](../../../aspose.font/font/) in ein anderes Format mit begrenztem Zeichensatz.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Das [Font](../../../aspose.font/font/)-Format, in das konvertiert werden soll. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Eine Sammlung von Zeichen­codes, die bestimmt, welche Glyphen im resultierenden Font enthalten sind. Übergeben Sie null, um das Font zu konvertieren, ohne den Glyphen‑Satz einzuschränken. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## Hinweise


Hinweis: TTF- und CFF-Schriftarten werden derzeit nur unterstützt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


Konvertiert die Schrift in ein anderes Format mit begrenztem Zeichensatz unter Verwendung der angegebenen Konvertierungsoptionen.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Das [Font](../../../aspose.font/font/)-Format, in das konvertiert werden soll. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | Eine Sammlung von Zeichen­codes, die bestimmt, welche Glyphen im resultierenden Font enthalten sind. Übergeben Sie null, um das Font zu konvertieren, ohne den Glyphen‑Satz einzuschränken. |
| options | const System::SharedPtr\<Conversion::ConversionOptions\>\& | Optionen, die den Konvertierungsprozess steuern. |

### ReturnValue

Ein Konvertierungsergebnis, das die konvertierte Schriftart und zusätzliche konversionsspezifische Informationen enthält, falls verfügbar

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Konvertiert die Schrift in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Das [Font](../../../aspose.font/font/)-Format, in das konvertiert werden soll. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Optionen, die den Konvertierungsprozess steuern. |

### ReturnValue

Ein Konvertierungsergebnis, das die konvertierte Schriftart und zusätzliche konversionsspezifische Informationen enthält, falls verfügbar.
## Hinweise


Hinweis: TTF- und CFF-Schriftarten werden derzeit nur unterstützt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
