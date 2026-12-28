---
title: "Aspose::Font::IFontEncoding::UnicodeToGid‑metod"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontEncoding::UnicodeToGid‑metod. Avkodar en unicode och returnerar glyph‑id. Glyph‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. Till exempel: Type1''s id är ett glyfnamn, en instans av (GlyphStringId)‑klassen. TTF''s id är ett heltalsindex, en instans av (GlyphUInt32Id)‑klassen i C++."
type: docs
weight: 500
url: /sv/cpp/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding::UnicodeToGid method


Avkodar en unicode och returnerar glyph‑id. Glyph‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../))‑klassen. TTF's id är ett heltalsindex, en instans av ([GlyphUInt32Id](../))‑klassen.

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::UnicodeToGid(uint32_t unicode)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | uint32_t | Unicode för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den angivna unicode‑n.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
