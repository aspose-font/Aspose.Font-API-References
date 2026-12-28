---
title: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode metod"
linktitle: "GidToUnicode"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode‑metod. Avkodar glyph‑id till unicode. Glyph‑id är ett unikt nummer för en glyph, vilket beror på teckensnittstyp. Till exempel: Type1''s id är ett glyph‑namn, en instans av klassen (GlyphStringId). TTF''s id är ett heltalsindex, en instans av klassen (GlyphUInt32Id) i C++."
type: docs
weight: 400
url: /sv/cpp/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding::GidToUnicode method


Avkodar glyph‑id till unicode. Glyph‑id är ett unikt nummer för en glyph, vilket beror på teckensnittstyp. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyph‑namn, en instans av klassen ([GlyphStringId](../)). TTF's id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Ttf::TtfEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑identifierare för symbolen som ska avkodas. |

### ReturnValue

Unicode‑värde relaterat till det angivna glyph‑id‑et.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
