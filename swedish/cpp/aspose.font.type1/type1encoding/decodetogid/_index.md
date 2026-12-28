---
title: "Aspose::Font::Type1::Type1Encoding::DecodeToGid metod"
linktitle: "DecodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Type1::Type1Encoding::DecodeToGid metod. Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för en glyph, vilket beror på typsnittstyp. Till exempel: Type1:s id är ett glyph‑namn, en instans av (GlyphStringId) klass. TTF:s id är ett heltalsindex, en instans av (GlyphUInt32Id) klass i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.type1/type1encoding/decodetogid/
---
## Type1Encoding::DecodeToGid method


Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för en glyph, vilket beror på typsnittstyp. Till exempel: [Type1](../../)'s id är ett glyph‑namn, en instans av ([GlyphStringId](../)) klass. TTF:s id är ett heltalsindex, en instans av ([GlyphUInt32Id](../)) klass.

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Type1::Type1Encoding::DecodeToGid(uint32_t charCode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCode | uint32_t | Teckenkod för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den angivna teckenkoden.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
