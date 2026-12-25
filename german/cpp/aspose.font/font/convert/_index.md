---
title: "Aspose::Font::Font::Convert Methode"
linktitle: "Convert"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Font::Convert Methode. Konvertiert die Font in ein anderes Format in C++."
type: docs
weight: 100
url: /de/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


Konvertiert die [Font](../) in ein anderes Format.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Das [Font](../)‑Format, in das konvertiert werden soll. |

### ReturnValue

[Font](../) converted into new format.
## Hinweise


Hinweis: TTF- und CFF-Schriftarten werden derzeit nur unterstützt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


Konvertiert die Schrift in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | Das [Font](../)‑Format, in das konvertiert werden soll. |
| options | System::SharedPtr\<Conversion::ConversionOptions\> | Optionen, die den Konvertierungsprozess steuern. |

### ReturnValue

Ein Konvertierungsergebnis, das die konvertierte Schriftart und zusätzliche konversionsspezifische Informationen enthält, falls verfügbar.
## Hinweise


Hinweis: TTF- und CFF-Schriftarten werden derzeit nur unterstützt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
