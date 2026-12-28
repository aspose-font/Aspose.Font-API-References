---
title: "Aspose::Font::IFontMetrics::GetKerningValue method"
linktitle: "GetKerningValue"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontMetrics::GetKerningValue method. Returnerar kerning-värde för teckenpar i C++."
type: docs
weight: 1500
url: /sv/cpp/aspose.font/ifontmetrics/getkerningvalue/
---
## IFontMetrics::GetKerningValue method


Returnerar kerningvärde för glyph‑paret.

```cpp
virtual double Aspose::Font::IFontMetrics::GetKerningValue(const System::SharedPtr<Glyphs::GlyphId> &prevGlyphId, const System::SharedPtr<Glyphs::GlyphId> &nextGlyphId)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| prevGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Första tecknet i paret. |
| nextGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../font/) storlek. |

### ReturnValue

Kerningvärde.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
