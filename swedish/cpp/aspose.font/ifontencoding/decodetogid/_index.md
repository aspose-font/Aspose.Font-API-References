---
title: "Aspose::Font::IFontEncoding::DecodeToGid‑metod"
linktitle: "DecodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontEncoding::DecodeToGid‑metod. Avkodar en teckenkod och returnerar glyph‑id. Glyph‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. Till exempel: Type1''s id är ett glyfnamn, en instans av (GlyphStringId)‑klassen. TTF''s id är ett heltalsindex, en instans av (GlyphUInt32Id)‑klassen. Obs: teckenkod är inte nödvändigtvis en unicode. Teckenkod är ett teckenindex i Font‑kodningens \"tabell\" i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding::DecodeToGid method


Avkodar en teckenkod och returnerar glyph‑id. Glyph‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../))‑klassen. TTF's id är ett heltalsindex, en instans av ([GlyphUInt32Id](../))‑klassen. Obs: teckenkod är inte nödvändigtvis en unicode. Teckenkod är ett teckenindex i [Font](../../font/)‑kodningens "tabell".

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGid(uint32_t charCode)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCode | uint32_t | Teckenkod för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till angiven charCode.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
