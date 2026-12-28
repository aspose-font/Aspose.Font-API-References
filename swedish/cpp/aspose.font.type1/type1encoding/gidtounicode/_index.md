---
title: "Aspose::Font::Type1::Type1Encoding::GidToUnicode‑metod"
linktitle: "GidToUnicode"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Type1::Type1Encoding::GidToUnicode‑metod. Avkodar Gid till Unicode. Glyph‑id är ett unikt nummer för en glyf, vilket beror på teckensnittstypen. Till exempel: Type1''s id är ett glyfnamn, en instans av klassen (GlyphStringId). TTF''s id är ett heltalsindex, en instans av klassen (GlyphUInt32Id) i C++."
type: docs
weight: 500
url: /sv/cpp/aspose.font.type1/type1encoding/gidtounicode/
---
## Type1Encoding::GidToUnicode method


Avkodar Gid till Unicode. Glyph‑id är ett unikt nummer för en glyf, vilket beror på teckensnittstypen. Till exempel: [Type1](../../)s id är ett glyfnamn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Type1::Type1Encoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑identifierare för symbolen som ska avkodas. |

### ReturnValue

Unicode‑värde relaterat till det angivna glyph‑id‑et.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
