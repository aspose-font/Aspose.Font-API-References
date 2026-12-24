---
title: "Aspose::Font::Ttf::TtfFontMetrics::MeasureString Methode"
linktitle: "MeasureString"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Ttf::TtfFontMetrics::MeasureString Methode. Misst den Text, der als Array von Zeichencodes dargestellt ist, und gibt die String-Breite in C++ zurück."
type: docs
weight: 1200
url: /de/cpp/aspose.font.ttf/ttffontmetrics/measurestring/
---
## TtfFontMetrics::MeasureString(const System::ArrayPtr\<uint32_t\>\&, double) method


Misst Text, dargestellt als Array von Zeichen-Codes, und gibt die Zeichenkettenbreite zurück.

```cpp
double Aspose::Font::Ttf::TtfFontMetrics::MeasureString(const System::ArrayPtr<uint32_t> &charCodes, double fontSize)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| charCodes | const System::ArrayPtr\<uint32_t\>\& | Textzeichenfolge, dargestellt als Array von Zeichencodes. |
| fontSize | double | [Font](../../../aspose.font/font/) Größe. |

### ReturnValue

String-Breite.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [TtfFontMetrics](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFontMetrics::MeasureString(const System::String\&, double) method


Misst die Zeichenkette und gibt die Breite der Zeichenkette zurück.

```cpp
double Aspose::Font::Ttf::TtfFontMetrics::MeasureString(const System::String &unicode, double fontSize) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| unicode | const System::String\& | Unicode-Zeichenfolge. |
| fontSize | double | [Font](../../../aspose.font/font/) Größe. |

### ReturnValue

String-Breite.

## Siehe auch

* Class [String](../../../system/string/)
* Class [TtfFontMetrics](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
