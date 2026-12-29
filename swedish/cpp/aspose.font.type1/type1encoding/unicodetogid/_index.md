---
title: "Aspose::Font::Type1::Type1Encoding::UnicodeToGid‑metod"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Type1::Type1Encoding::UnicodeToGid‑metod. Returnerar GlyphId för Unicode. Eller notdef om teckensnittet inte innehåller en glyf för Unicode. Glyph‑id är ett unikt nummer för en glyf, vilket beror på teckensnittstypen. Till exempel: Type1''s id är ett glyfnamn, en instans av klassen (GlyphStringId). TTF''s id är ett heltalsindex, en instans av klassen (GlyphUInt32Id) i C++."
type: docs
weight: 600
url: /sv/cpp/aspose.font.type1/type1encoding/unicodetogid/
---
## Type1Encoding::UnicodeToGid method


Returnerar GlyphId för Unicode. Eller notdef om teckensnittet inte innehåller en glyf för Unicode. Glyph‑id är ett unikt nummer för en glyf, vilket beror på teckensnittstypen. Till exempel: [Type1](../../)s id är ett glyfnamn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Type1::Type1Encoding::UnicodeToGid(uint32_t unicode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | uint32_t | Unicode för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den angivna unicode‑n.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
