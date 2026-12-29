---
title: "Aspose::Font::Ttf::TtfEncoding::DecodeToGid metod"
linktitle: "DecodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfEncoding::DecodeToGid metod. TTF‑fontens DecodeToGlyphId‑implementation hittar unicode‑tabellen och returnerar glyph‑id för en unicode‑tecken. Glyph‑id är ett unikt nummer för en glyph, vilket beror på teckensnittstyp. Till exempel: Type1''s id är ett glyph‑namn, en instans av klassen (GlyphStringId). TTF''s id är ett heltalsindex, en instans av klassen (GlyphUInt32Id) i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding::DecodeToGid method


TTF [Font](../../../aspose.font/font/)'s DecodeToGlyphId‑implementation hittar unicode‑tabellen och returnerar glyph‑id för ett unicode‑tecken. Glyph‑id är ett unikt nummer för en glyph, vilket beror på teckensnittstyp. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyph‑namn, en instans av klassen ([GlyphStringId](../)). TTF's id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Ttf::TtfEncoding::DecodeToGid(uint32_t unicode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | uint32_t | Teckenkod för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den angivna teckenkoden.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
