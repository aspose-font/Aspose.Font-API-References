---
title: "Aspose::Font::FontMetrics::GetGlyphBBox metod"
linktitle: "GetGlyphBBox"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::FontMetrics::GetGlyphBBox metod. Returnerar glyph‑BBox. Returnerar FontBBox om BBox inte var definierad för glyphen. Kan åsidosättas av specifika teckenkodnings‑ärvda klasser i C++."
type: docs
weight: 1300
url: /sv/cpp/aspose.font/fontmetrics/getglyphbbox/
---
## FontMetrics::GetGlyphBBox method


Returnerar glyph‑BBox. Returnerar [FontBBox](../../fontbbox/) om BBox inte var definierad för glyphen. Kan åsidosättas av specifika teckenkodnings‑ärvda klasser.

```cpp
System::SharedPtr<Aspose::Font::FontBBox> Aspose::Font::FontMetrics::GetGlyphBBox(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑identifierare. |

### ReturnValue

Glyph‑BBox.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontBBox](../../fontbbox/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [FontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
