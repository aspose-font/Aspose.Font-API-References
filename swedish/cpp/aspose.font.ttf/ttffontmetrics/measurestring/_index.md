---
title: "Aspose::Font::Ttf::TtfFontMetrics::MeasureString method"
linktitle: "MeasureString"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfFontMetrics::MeasureString method. Mäter text som representeras som en array av teckenkoder och returnerar strängbredden i C++."
type: docs
weight: 1200
url: /sv/cpp/aspose.font.ttf/ttffontmetrics/measurestring/
---
## TtfFontMetrics::MeasureString(const System::ArrayPtr\<uint32_t\>\&, double) method


Mäter text som representeras som en array av teckenkoder och returnerar strängbredd.

```cpp
double Aspose::Font::Ttf::TtfFontMetrics::MeasureString(const System::ArrayPtr<uint32_t> &charCodes, double fontSize)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCodes | const System::ArrayPtr\<uint32_t\>\& | Textsträng som representeras som en array av teckenkoder. |
| fontSize | double | Storlek på [Font](../../../aspose.font/font/). |

### ReturnValue

Strängbredd.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [TtfFontMetrics](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFontMetrics::MeasureString(const System::String\&, double) method


Mäter sträng och returnerar strängbredd.

```cpp
double Aspose::Font::Ttf::TtfFontMetrics::MeasureString(const System::String &unicode, double fontSize) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | const System::String\& | Unicode-sträng. |
| fontSize | double | Storlek på [Font](../../../aspose.font/font/). |

### ReturnValue

Strängbredd.

## Se även

* Class [String](../../../system/string/)
* Class [TtfFontMetrics](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
