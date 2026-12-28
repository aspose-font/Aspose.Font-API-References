---
title: "Aspose::Font::IFontEncoding::GidToUnicode‑metod"
linktitle: "GidToUnicode"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontEncoding::GidToUnicode‑metod. Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. Till exempel: Type1''s id är ett glyfnamn, en instans av (GlyphStringId)‑klassen. TTF''s id är ett heltalsindex, en instans av (GlyphUInt32Id)‑klassen i C++."
type: docs
weight: 400
url: /sv/cpp/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding::GidToUnicode method


Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../))‑klassen. TTF's id är ett heltalsindex, en instans av ([GlyphUInt32Id](../))‑klassen.

```cpp
virtual uint32_t Aspose::Font::IFontEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑identifierare för symbolen som ska avkodas. |

### ReturnValue

Unicode‑värde relaterat till det angivna glyph‑id‑et.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
